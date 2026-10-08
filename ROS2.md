# ROS 2

This user manual describes how to program the Robobo robot using **ROS 2 (Robot Operating System 2)** with the modern [robobo_ros2](https://github.com/rodrigo-mintin/robobo_ros2) repository.

The `robobo_ros2` project implements high-performance **Virtual ROS 2 Nodes** written in Python (`rclpy`) tested on modern distributions such as **ROS 2 Jazzy** and **ROS 2 Humble**. It connects seamlessly to the entire Robobo ecosystem:
* **Physical Robobo Robots:** Connects over Wi-Fi/IP to the official Robobo mobile app running on an Android smartphone mounted on the robotic base.
* **Unity Robobo Simulator:** Fully compatible with the [Unity Robobo Simulator (RoboboSim)](https://github.com/mintforpeople/robobo-programming/wiki/Unity). The simulator is accessible through its IP address:
  - **`localhost`** or **`127.0.0.1`** when running ROS 2 natively on the same host machine.
  - **`host.docker.internal`** when the ROS 2 virtual nodes are launched from within a **Docker container** to bridge into the simulator running on the host OS.
  - Supports single-robot and multi-robot simulations using the `robot_id` parameter.

---

## What's Included?

* **Robotic Base (ROB):** 
  - Standard differential drive velocity control (`cmd_vel`) with safety watchdog timeout.
  - Odometry publisher (`odom`) and dynamic TF broadcaster (`odom` $\rightarrow$ `base_footprint`).
  - 8 Infrared (IR) distance sensors (published as raw readings and standard `sensor_msgs/Range`).
  - Base battery level monitoring.
  - Pan and tilt motor position monitoring, synchronous services, and asynchronous actions with progress feedback.
  - Wheel position encoders, speed monitoring, and movement services/actions (`MoveWheelsTime`, `MoveWheelsDegrees`, etc.).
  - Multi-LED RGB color control services.

* **Smartphone Modules:**
  - Standard ROS 2 IMU (`sensor_msgs/Imu`) with orientation quaternions and linear acceleration.
  - Camera video streaming (`sensor_msgs/Image` and `sensor_msgs/CameraInfo`) with front/back camera switching.
  - Computer vision pipelines: ArUco marker tracking, QR code detection, color blob tracking, and real-time object recognition.
  - Audio and speech: Text-to-Speech (`say_text`), sound effects, musical notes playback, ambient noise SPL level (dB), and musical note detection.
  - Interaction: Touchscreen tap and fling gesture event detection, and facial emotion display.

* **Simulation Module (RoboboSim Integration):**
  - Ground-truth robot location topics (`robot_location`, `location`) and standard ROS 2 `Pose`.
  - Interactive simulation object discovery and tracking (`objects`, `object`) with translation, Euler rotation, and Pose.
  - Robot repositioning (`change_robot_location`, `set_robot_location`) and full simulation scene reset (`reset_simulation`).
  - Object query and manipulation services (`get_objects`, `get_object_location`, `set_object_location`).
  - Standalone simulation bridge node (`robobo_sim_node`) with dynamic TF broadcasting (`world` -> `<object_id>`).

---

## Documentation Sections

* **[Configuration & Quickstart](https://github.com/mintforpeople/robobo-programming/wiki/Using-Robobo-ROS2)**  
  Installation of `robobo_ros2` and `robobo_ros2_interfaces`, workspace setup, launch files, parameter configuration, Docker vs host Unity simulator IP setup, running the demo, and CLI usage.

* **[Robobo Topics and Sensors](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Sensors-ROS2)**  
  Complete reference for all published topics, message formats, sensor ranges, frame IDs, and data structures.

* **[Robobo Services and Actions](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Services-ROS2)**  
  Comprehensive catalog of all ROS 2 services and actions for base actuation, movement, audio, camera, vision, and emotion control.

* **[Android Setup](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Developer-ROS2-Android)**  
  Guide to setting up the Robobo Android application, Bluetooth pairing, and network connection.
