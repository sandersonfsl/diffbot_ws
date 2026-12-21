# Technical Overview

Deeper detail on specific subsystems — how they work and how to drive/verify them individually. For what each package does at a glance, see the Packages table in the main [README](../README.md).

## ros2_control

Wheel velocity control goes through `ros2_control`, configured in `diffbot_controller/config/diffbot_controllers.yaml` and picked at launch via `use_simple_controller`:

- **`simple_controller`** (default) — hand-built path: `simple_controller.cpp` converts `cmd_vel` to wheel velocities via differential-drive inverse kinematics, no odometry.
- **`diffbot_controller`** (`use_simple_controller:=False`) — built-in `diff_drive_controller`, also publishes `/odom` + TF and enforces velocity/acceleration limits.

```sh
ros2 launch diffbot_controller controller.launch.py                              # simple_controller (default)
ros2 launch diffbot_controller controller.launch.py use_simple_controller:=False  # diff_drive_controller
```

## Sensor fusion (EKF)

`diffbot_localization` fuses noisy wheel odometry (`odom_noisy`) with IMU data via `robot_localization` (`ekf.yaml`), publishing TF for `base_footprint_ekf`/`imu_link_ekf` and `/odometry/filtered`. Simulation-only (`simulated_robot.launch.py`); not wired into `real_robot.launch.py`.

**Gotcha**: `ekf_filter_node` defaults to wall-clock time. In Gazebo, odom/IMU messages are stamped with sim time — if `use_sim_time` isn't set, the EKF's time-validity check silently rejects every measurement, so it never finishes initializing and never publishes TF (inputs still look healthy on `ros2 topic hz`). Fixed by plumbing `use_sim_time` through `local_localization.launch.py`, set `true` from `simulated_robot.launch.py`.

## AMCL vs SLAM (`use_slam`)

Both bringup launch files default to `use_slam:=false`: `nav2_map_server` loads a known map (`map_name`) and `nav2_amcl` localizes against it (particle filter). `use_slam:=true` swaps in `slam_toolbox` instead, building a new map live. `nav2_lifecycle_manager` brings either stack up. Independent of the EKF — AMCL/SLAM work in the `map` frame, the EKF fuses odom+IMU one layer below.

## Mapping (`mapping_with_known_poses`)

Hand-built occupancy grid mapper in `diffbot_mapping`: consumes `/scan` + TF (ground-truth pose), raycasts each scan with Bresenham's line algorithm, and updates cell occupancy via a log-odds inverse sensor model (log-odds instead of raw probability so updates are a simple add, no overflow near 0/1). Run manually, not part of bringup — used to produce the static maps (`small_house`, `small_warehouse`) that `nav2_map_server` loads later.

## Path & motion planning (standalone)

`diffbot_planning` and `diffbot_motion` are not wired into bringup — run them manually alongside `simulated_robot.launch.py` (with a map/AMCL running) to try them out:

```sh
ros2 run diffbot_planning a_star_planner      # /map + /goal_pose -> /a_star/path
ros2 run diffbot_motion pd_motion_planner     # /a_star/path -> /cmd_vel (PD path tracking)
```

`dijkstra_planner` works the same way, publishing `/dijkstra/path` instead, but reads `/costmap` (see [Costmap](#costmap)) instead of `/map`; `a_star_planner` still reads `/map`. `pure_pursuit` (`diffbot_motion`) is an alternative to `pd_motion_planner` with the same input/output topics.

Why these specific algorithms:
- Graph built via **cell decomposition** over the occupancy grid (not a visibility graph or Voronoi diagram) — it's grid-native, no extra geometry needed on top of `nav_msgs/OccupancyGrid`.
- **A*** is Dijkstra plus a Manhattan-distance heuristic — same optimality guarantee, fewer cells expanded.
- **Costmap-based cost** (Dijkstra): with a costmap the best path is the lowest total cost, not the fewest cells, so the planner may take a slightly longer route that stays clear of obstacles.
- **PD, no I term**: a continuously re-planned path tracker has little steady-state error to fight, unlike a fixed-setpoint controller.

Both get rewritten as Nav2 plugins (global planner / controller server) in a later phase — these standalone nodes are the first-principles version, kept as-is rather than superseded.

## Costmap

`diffbot_navigation/config/costmap.yaml` configures a standalone `nav2_costmap_2d` node with three layers: `static_layer` (from `/map`), `obstacle_layer` (from `/scan`) and `inflation_layer`. The merged grid (values 0–255) is published on `/costmap`.

Why: a plain occupancy grid treats the robot as a point and knows nothing about obstacles that appeared after mapping. The costmap inflates obstacles by the robot's footprint and adds a cost gradient around them, so planners keep their distance.

Not wired into bringup. Run it manually (needs `ros-humble-nav2-costmap-2d`); the node is a lifecycle node, so configure and activate it:

```sh
ros2 run nav2_costmap_2d nav2_costmap_2d --ros-args --params-file src/diffbot_navigation/config/costmap.yaml
ros2 lifecycle set /costmap configure
ros2 lifecycle set /costmap activate
```

In a later phase Nav2's global/local costmaps (inside `planner_server`/`controller_server`) replace this standalone node.

## twist_mux priority

`twist_mux_topics.yaml` arbitrates `cmd_vel` sources by priority: `joystick` (99) > `keyboard` (90) > `navigation` (80, fed by `pd_motion_planner`/`pure_pursuit`). Manual input always overrides autonomous commands.

## Hardware interface (`diffbot_firmware`)

Real robot only. `diffbot_interface` is a `hardware_interface::SystemInterface` plugin talking to an Arduino Nano over `LibSerial` (`/dev/arduino`, udev-pinned), running the `robot_control` sketch (wheel velocity commands in, encoder ticks out). `mpu6050_driver.py` reads the IMU over I2C and publishes `/imu/out`.

## Safety stop (`diffbot_utils`)

`safety_stop` watches `/scan`: inside the danger zone it publishes `twist_mux`'s `safety_stop` lock (blocks all `cmd_vel`); inside the warning zone it calls the joystick's `joy_turbo_increase`/`decrease` actions to cut speed instead of stopping outright.

## Comparing odometry (PlotJuggler)

With Gazebo, `controller.launch.py` and `local_localization.launch.py` all running, install and open PlotJuggler:

```sh
sudo apt install -y ros-humble-plotjuggler-ros
ros2 run plotjuggler plotjuggler
```

Streaming → Start: "ROS2 Topic Subscriber", pick `/diffbot_controller/odom` (truth), `/diffbot_controller/odom_noisy` (noisy), and `/odometry/filtered` (EKF output). Plot `pose/pose/position/x` vs `.../y` from each on the same XY plot to compare trajectories visually.
