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
