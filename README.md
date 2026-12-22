# DiffBot

An autonomous differential-drive robot built from scratch in ROS 2 — control, odometry, localization, SLAM, path planning, and navigation.

Following the base structure of Antonio Brandi's "Self-Driving and ROS 2 - Learn by Doing" course, reimplemented from scratch for ROS 2 Humble.

<p align="center">
  <img src="media/diffbot_final.gif" width="80%">
  <br>
  <sub>SLAM and Nav2 on the real robot — full video: <a href="media/diffbot_final.mp4">diffbot_final.mp4</a></sub>
</p>

## The Robot

<p align="center">
  <img src="media/diffbot_1.jpg" width="32%">
  <img src="media/diffbot_2.jpg" width="32%">
  <img src="media/diffbot_3.jpg" width="32%">
</p>

<p align="center">
  <img src="media/diffbot_teleop.gif" width="60%">
  <br>
  <sub>Joystick teleop — full clip: <a href="media/diffbot_teleop.MOV">diffbot_teleop.MOV</a></sub>
</p>

<p align="center">
  <img src="media/diffbot_slam.gif" width="60%">
  <br>
  <sub>Real-world SLAM — robot camera (top) and RViz2 (bottom). Full clip: <a href="media/diffbot_live_slam_split.mp4">diffbot_live_slam_split.mp4</a></sub>
</p>

<p align="center">
  <img src="media/diffbot_nav2_goal.gif" width="60%">
  <br>
  <sub>Nav2 Goal in RViz2 on the real robot — full project video (SLAM, Nav2 goal, real-robot path following): <a href="media/diffbot_final.mp4">diffbot_final.mp4</a></sub>
</p>

Sensors: MPU6050 IMU and an [RPLIDAR C1](datasheets/rplidar_c1_datasheet.pdf) 2D LiDAR. Full wiring diagram: [`docs/schematics/diffbot_full_wiring.png`](docs/schematics/diffbot_full_wiring.png) ([Fritzing source](docs/schematics/diffbot_full_wiring.fzz)).

## Roadmap

- **Phase 1 — Control & Odometry**: ROS2 basics, locomotion, control, kinematics, TF2, odometry, sensor fusion (EKF).
- **Phase 2 — Localization & Mapping**: probability, global localization, sensors, maps, SLAM.
- **Phase 3 — Planning & Navigation**: path/motion planning, obstacle avoidance, Nav2, decision making.

All three phases run in simulation and on the real robot. Real-robot Nav2 depends on a stable power supply and Wi-Fi link — see [docs/troubleshooting.md](docs/troubleshooting.md).

## Quick Start

Requires [Git LFS](https://git-lfs.com/) (media + Gazebo world models) and git submodules (`src/sllidar_ros2`):

```sh
git lfs install
git clone --recurse-submodules https://github.com/sandersonfsl/diffbot_ws.git
cd diffbot_ws
colcon build
. install/setup.bash
```

```sh
ros2 launch diffbot_bringup simulated_robot.launch.py   # Gazebo + controller + joystick + EKF + AMCL/SLAM + Nav2
ros2 launch diffbot_bringup real_robot.launch.py        # RPLIDAR + diffbot_firmware + controller + joystick + AMCL/SLAM + Nav2
```

Both take `use_slam` (default `false`: AMCL against `map_name`, default `small_house`; `true`: build a new map with `slam_toolbox`) and `simulated_robot.launch.py` also takes `world_name`:

```sh
ros2 launch diffbot_bringup simulated_robot.launch.py world_name:=small_house use_slam:=true
ros2 launch diffbot_bringup real_robot.launch.py use_slam:=true
```

Trouble building or launching? See [docs/troubleshooting.md](docs/troubleshooting.md). Setting up the real robot (Raspberry Pi, Docker, Arduino) or mapping your own environment? See [docs/raspberry_pi_setup.md](docs/raspberry_pi_setup.md).

## Structure

```
diffbot_ws/
├── src/            # ROS2 packages (see Packages below)
├── docs/           # setup/troubleshooting guides, wiring schematics
├── media/          # photos/videos (Git LFS)
└── notes/          # personal study notes (not pushed to GitHub)
```

## Packages

| Package | Purpose | Docs |
| --- | --- | --- |
| `diffbot_description` | 3D robot model (URDF/Xacro), geometry, simulation parameters | |
| `diffbot_msgs` | Custom msg/srv/action definitions | |
| `diffbot_controller` | ros2_control controllers, differential-kinematics node, joystick teleop | [technical overview](docs/technical_overview.md) |
| `diffbot_localization` | EKF sensor fusion (wheel odom + IMU) and AMCL global localization | [technical overview](docs/technical_overview.md) |
| `diffbot_mapping` | Occupancy grid mapping and SLAM (`slam_toolbox`) | [technical overview](docs/technical_overview.md) |
| `diffbot_firmware` | Real hardware: Arduino interface, IMU driver, Arduino sketches | [setup](docs/raspberry_pi_setup.md), [technical overview](docs/technical_overview.md) |
| `diffbot_utils` | LiDAR-based safety stop | [technical overview](docs/technical_overview.md) |
| `diffbot_planning` | Nav2 global planner plugins (Dijkstra, A*) | [technical overview](docs/technical_overview.md) |
| `diffbot_motion` | Nav2 controller plugins (PD, Pure Pursuit) | [technical overview](docs/technical_overview.md) |
| `diffbot_navigation` | Nav2 servers, costmaps and behavior trees, with launch | [technical overview](docs/technical_overview.md) |
| `diffbot_bringup` | Top-level launch files (simulated and real robot) | |

## Acknowledgments

DiffBot is a from-scratch reimplementation of the robot built in Antonio Brandi's "Self-Driving and ROS 2 - Learn by Doing" course series — every package here was written independently, following the course's structure and design as a reference, not copied from it. The original course repos are licensed under the Apache License 2.0:

- [Self-Driving and ROS 2 - Learn by Doing! Odometry & Control](https://github.com/AntoBrandi/Self-Driving-and-ROS-2-Learn-by-Doing-Odometry-Control)
- [Self-Driving and ROS 2 - Learn by Doing! Map & Localization](https://github.com/AntoBrandi/Self-Driving-and-ROS-2-Learn-by-Doing-Map-Localization)
- [Self-Driving and ROS 2 - Learn by Doing! Plan & Navigation](https://github.com/AntoBrandi/Self-Driving-and-ROS-2-Learn-by-Doing-Plan-Navigation)

## License

Licensed under the [Apache License 2.0](LICENSE), matching the license of the course material this project is based on.
