# Troubleshooting

- **Gazebo inside Docker**: if `ros2 launch diffbot_description gazebo.launch.py` starts but the spawn node (`ros_gz_sim create`) loops forever on `Requesting list of world names` and the Gazebo GUI stays black/frozen, Ignition Transport is likely picking the wrong network interface for discovery (common on hosts with multiple NICs/Docker bridges). Fix by pinning discovery to loopback before launching:

  ```sh
  export GZ_IP=127.0.0.1
  export IGN_IP=127.0.0.1
  ros2 launch diffbot_description gazebo.launch.py
  ```

- **Simulated worlds other than empty** (`small_house`, `small_warehouse` — used for mapping/localization testing): world files live in `diffbot_description/worlds/`; the ~95MB of AWS RoboMaker furniture/wall models they reference live in `diffbot_description/models/`, tracked via Git LFS (make sure `git lfs pull` has actually run). Then:

  ```sh
  ros2 launch diffbot_bringup simulated_robot.launch.py world_name:=small_house
  ```

- **Dependencies**: declared per-package in each `package.xml`. Install them all with:

  ```sh
  rosdep update
  rosdep install --from-paths src --ignore-src -r -y
  ```

- **Nav2 plugin names on Humble**: built-in plugins use `/` (`nav2_behaviors/Spin`, `nav2_smac_planner/SmacPlanner2D`), not `::`. A wrong name makes the server abort with `class ... does not exist`, the lifecycle manager shuts everything down and RViz shows Navigation `inactive`.

- **`map_saver_server` crashes** (`InvalidParameterTypeException`): `free_thresh_default` / `occupied_thresh_default` must be passed as floats, not strings.

- **Joystick stops responding**: `safety_stop` publishes a `twist_mux` lock (priority 255) when something is inside `danger_distance` (0.2 m), which blocks *all* `cmd_vel`, joystick included. Move the robot away from the obstacle; check with `ros2 topic echo /safety_stop`.

- **RViz Navigation panel shows `Localization: inactive`**: expected with `use_slam:=true` — only `lifecycle_manager_slam` and `lifecycle_manager_navigation` exist, no `lifecycle_manager_localization`.

- **Nav2 deactivates by itself on the real robot** (`CRITICAL FAILURE: SERVER controller_server IS DOWN ... heartbeat`): the Pi stalled long enough to miss the lifecycle bond heartbeat. `navigation.launch.py` raises `bond_timeout` to 10 s, but the root cause is usually power: check `vcgencmd get_throttled` (`0x50000` = undervoltage + throttling happened). Use a charged battery and a power path that holds 5 V/5 A for the Pi under motor load.

- **Delayed `/scan`/TF, `Message Filter dropping message`, slow RViz over Wi-Fi**: measure with `ping` (jitter/loss) and `ros2 topic delay /scan`. The Bluetooth joystick shares the 2.4 GHz radio with Wi-Fi and can disturb the link; it is required for the project, so prefer a 5 GHz Wi-Fi network (or Ethernet while testing).
