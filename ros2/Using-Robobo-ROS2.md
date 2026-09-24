# Using Robobo with ROS 2

This guide describes how to set up, configure, and run ROS 2 with the Robobo educational robot using the new [robobo_ros2](https://github.com/rodrigo-mintin/robobo_ros2) repository.

The `robobo_ros2` repository implements **Virtual ROS 2 Nodes** in Python (`rclpy`) that bridge the Robobo ecosystem—both the physical robot and the [Unity Robobo Simulator (RoboboSim)](https://github.com/mintforpeople/robobo-programming/wiki/Unity)—with modern ROS 2 distributions (tested on **ROS 2 Jazzy**, **ROS 2 Humble**, etc.).

---

## Architecture Overview

Rather than running an embedded ROS 2 DDS middleware stack directly on mobile operating systems, `robobo_ros2` runs natively on your computer (Linux, macOS, or Windows), within a Docker container (see [Docker Environment](#docker-environment-pc-robobo)), or on an onboard single-board computer (such as a Raspberry Pi).

```
+-------------------------------------------------------------+
|                     Robobo Ecosystem                        |
|                                                             |
|   [Real Robot: Robobo App]       [Unity Robobo Simulator]   |
|      (Android over Wi-Fi)          (RoboboSim Simulator)    |
+------------------------------+------------------------------+
                               | Network Socket (IP / Host)
                               v
+-------------------------------------------------------------+
|                 robobo_ros2 (Virtual Nodes)                 |
|                                                             |
|   * robobopy, robobopy_videostream & robobosim SDK          |
|   * robobo_container (Multi-threaded Executor Node)         |
|     - RoboboBaseNode (Wheels, IR, Battery, Pan/Tilt, TF)   |
|     - Smartphone Nodes (IMU, Camera, Vision, Audio, etc.)   |
|     - SimNode (Location, Pose, Teleport, Reset Sim)         |
+------------------------------+------------------------------+
                               | Native ROS 2 Middleware
                               v
+-------------------------------------------------------------+
|                     ROS 2 User Nodes                        |
|                                                             |
|   Topics: /cmd_vel, /odom, /camera/image_raw, /sim/pose, ...|
|   Services: /set_led, /move_wheels, /sim/change_robot_...,  |
|             /sim/reset_simulation                           |
|   Actions: /move_wheels_time, /move_pan, /move_tilt         |
+-------------------------------------------------------------+
```

### Repository Structure

The [rodrigo-mintin/robobo_ros2](https://github.com/rodrigo-mintin/robobo_ros2) repository contains two packages:

1. **`robobo_ros2`**: The main Python package containing node implementations, the container node (`robobo_container`), sample demo script, configuration files, and launch files.
2. **`robobo_ros2_interfaces`**: The custom ROS 2 message, service, and action definition package (`msg`, `srv`, `action`).

---

## Connecting to Robobo (Physical Robot & Simulator)

The `robobo_ros2` virtual nodes communicate with Robobo over a network socket. The connection mechanism is completely **agnostic** to whether you are communicating with a physical robot or the [Unity Robobo Simulator (RoboboSim)](https://github.com/mintforpeople/robobo-programming/wiki/Unity): both expose the exact same network protocol and are controlled via the `ip` parameter.

Specify the `ip` parameter according to your environment:

| Target Environment | `ip` Value | Example |
|---|---|---|
| **Physical Robot** | Wi-Fi IP address shown in the Robobo Android app | `ip:=192.168.1.50` |
| **Simulator on Same Machine (Localhost)** | `127.0.0.1` or `localhost` | `ip:=127.0.0.1` |
| **Simulator on Host OS (from Docker Container)** | `host.docker.internal` | `ip:=host.docker.internal` |

### Multi-Robot Simulation
When simulating multiple robots in Unity RoboboSim, each simulated robot is identified by its `robot_id` index (`0`, `1`, `2`, ...). You can launch a container node for each robot in distinct namespaces by specifying both `robot_name` and `robot_id`:

```bash
# Robot 0
ros2 launch robobo_ros2 robobo.launch.py ip:=<ROBOBO_IP_OR_HOST> robot_name:=0 robot_id:=0

# Robot 1
ros2 launch robobo_ros2 robobo.launch.py ip:=<ROBOBO_IP_OR_HOST> robot_name:=1 robot_id:=1
```

---

## Prerequisites & Installation

### 1. Python Dependencies

Ensure that `robobopy`, `robobopy_videostream`, and `robobosim` are installed in your Python environment:

```bash
pip install robobopy robobopy_videostream robobosim
```

*(Alternatively, from inside the cloned repository root: `pip install -r robobo_ros2/requirements.txt`)*

### 2. Workspace Setup and Compilation

Create or navigate to your ROS 2 colcon workspace (e.g. `~/ros2_ws`):

```bash
# Navigate to your workspace source directory
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src

# Clone the robobo_ros2 repository
git clone https://github.com/rodrigo-mintin/robobo_ros2.git
```

Build the workspace using `colcon`:

**Linux / macOS (Bash):**
```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

**Windows (PowerShell):**
```powershell
cd C:\path\to\ros2_ws
colcon build --symlink-install
.\install\setup.ps1
```

**Windows (Command Prompt):**
```cmd
cd C:\path\to\ros2_ws
colcon build --symlink-install
call install\setup.bat
```

> [!TIP]
> Always remember to source your workspace setup script in every new terminal before running ROS 2 commands.

---

## Running the Robobo Container

The core executable is `robobo_container`. It establishes the connection to the Robobo hardware or simulator and spins up the base node along with all specified smartphone modules.

### Option 1: Direct Execution (`ros2 run`)

Run the container node passing the target address and robot identifiers:

```bash
ros2 run robobo_ros2 robobo_container --ros-args -p ip:=<ROBOBO_IP_OR_HOST> -p robot_name:=<ROBOT_NAME> -p robot_id:=<ROBOT_ID>
```

*Examples:*
* **Physical Robot:**
  ```bash
  ros2 run robobo_ros2 robobo_container --ros-args -p ip:=192.168.1.50 -p robot_name:=0
  ```
* **Simulator on Same Machine:**
  ```bash
  ros2 run robobo_ros2 robobo_container --ros-args -p ip:=127.0.0.1 -p robot_name:=0 -p robot_id:=0
  ```
* **Simulator from inside Docker:**
  ```bash
  ros2 run robobo_ros2 robobo_container --ros-args -p ip:=host.docker.internal -p robot_name:=0 -p robot_id:=0
  ```

### Option 2: Using the Launch File (`ros2 launch`)

A launch file is provided at `robobo_ros2/launch/robobo.launch.py`:

```bash
# Launch with target address (defaults: ip:='127.0.0.1', robot_name:='0', robot_id:=0)
ros2 launch robobo_ros2 robobo.launch.py ip:=<ROBOBO_IP_OR_HOST> robot_name:=0 robot_id:=0

# Launch using a YAML parameters configuration file
ros2 launch robobo_ros2 robobo.launch.py params_file:=/path/to/params.yaml
```

### Option 3: Using a YAML Configuration File

A sample configuration is available in `robobo_ros2/config/sample.yaml`:

```yaml
robobo_container:
  ros__parameters:
    robot_name: "0"
    ip: localhost
    robot_id: 0

    modules:
      - imu
      - brightness
      - speech
      - audio
      - noise
      - emotion
      - camera
      - qr
      - aruco
      - blob
      - object_recognition
      - touch
      - sim
```

Run with the YAML configuration file:
```bash
ros2 run robobo_ros2 robobo_container --ros-args --params-file /path/to/sample.yaml
```

---

## Configuration Parameters

### Container & Connection Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `ip` | `string` | `'127.0.0.1'` | Target IP or hostname: Android device Wi-Fi IP (e.g. `'192.168.1.50'`), `'127.0.0.1'` / `'localhost'` for local simulator, or `'host.docker.internal'` when running inside Docker. |
| `robot_name` | `string` | `'0'` | Robot identifier used in the ROS namespace (`/robobo/robot_<name>/...`). |
| `robot_id` | `int` | `0` | Robot index for multi-robot simulation in Unity RoboboSim. |
| `modules` | `list` | *All modules* | List of smartphone & simulation modules to load. Supported: `imu`, `brightness`, `speech`, `audio`, `noise`, `emotion`, `camera`, `qr`, `aruco`, `blob`, `object_recognition`, `touch`, `sim`. |

### Base Node Kinematics & Odometry Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `wheel_radius` | `float` | `0.032` | Wheel radius in meters (32 mm). |
| `track_width` | `float` | `0.1435` | Distance between wheels in meters (14.35 cm). |
| `max_wheel_speed` | `float` | `100.0` | Maximum hardware wheel speed value (0–100). |
| `max_wheel_rad_s` | `float` | `10.0` | Maximum wheel angular speed in rad/s corresponding to 100% speed. |
| `cmd_vel_timeout` | `float` | `0.5` | Safety watchdog timeout in seconds for `cmd_vel` velocity commands. Motors stop if no command is received within this window. |
| `publish_tf` | `bool` | `true` | Whether to broadcast the TF transform from `odom_frame_id` to `base_frame_id`. |
| `odom_frame_id` | `string` | `'odom'` | Frame ID for published odometry. |
| `base_frame_id` | `string` | `'base_footprint'` | Child frame ID for published odometry and TF. |

### SimNode Parameters (RoboboSim)

| Parameter | Type | Default | Description |
|---|---|---|---|
| `frequency` | `float` | `10.0` | Publishing rate in Hz for periodic robot location polling fallback. Set to `0.0` to publish exclusively on event updates from the simulator. |

---

## Running the Demonstration

The repository includes a ready-to-run demo (`sample_demo`) that tests LEDs, timed wheel movement, and pan/tilt motors using the ROS 2 services and actions.

### Option A: Launch Container and Demo Together
```bash
ros2 launch robobo_ros2 sample_demo.launch.py ip:=<ROBOBO_IP_OR_HOST> robot_name:=0 robot_id:=0
```

### Option B: Run Demo Against an Existing Container
Terminal 1:
```bash
ros2 launch robobo_ros2 robobo.launch.py ip:=<ROBOBO_IP_OR_HOST>
```

Terminal 2:
```bash
ros2 run robobo_ros2 sample_demo --ros-args -p ip:=<ROBOBO_IP_OR_HOST> -p robot_name:=0
```

*(Replace `<ROBOBO_IP_OR_HOST>` with your target address: the Android device IP, `127.0.0.1`, or `host.docker.internal`)*

---

## RoboboSim Simulation Features

When running with [RoboboSim (Unity Simulator)](https://github.com/mintforpeople/robobo-programming/wiki/Unity), `robobo_container` automatically starts `SimNode` (via the default `sim` module) which connects to RoboboSim's WebSocket interface on port `50505` using [robobosim.py](https://github.com/mintforpeople/robobosim.py).

### Published Topics
* `/robobo/robot_<name>/sim/robot_location` (`robobo_ros2_interfaces/msg/RobotLocation`): Global coordinates (robot ID, position `x, y, z`, and Euler angles `pitch, yaw, roll` in degrees).
* `/robobo/robot_<name>/sim/location`: Alias of `robot_location`.
* `/robobo/robot_<name>/sim/pose` (`geometry_msgs/msg/Pose`): Standard ROS 2 pose with position and quaternion orientation converted from Euler degrees.

### Available Services
* `/robobo/robot_<name>/sim/change_robot_location` (`robobo_ros2_interfaces/srv/ChangeRobotLocation`): Teleports the robot to a new position and rotation in world coordinates.
* `/robobo/robot_<name>/sim/set_robot_location`: Alias for `change_robot_location`.
* `/robobo/robot_<name>/sim/reset_simulation` (`robobo_ros2_interfaces/srv/ResetSimulation`): Restores the simulation scene, objects, and robot to their initial states.

### Quick Simulation CLI Commands
```bash
# Echo simulator robot location
ros2 topic echo /robobo/robot_0/sim/robot_location

# Echo standard pose
ros2 topic echo /robobo/robot_0/sim/pose

# Reposition robot to x=1.0, y=0.0, z=2.0 with yaw=90 degrees
ros2 service call /robobo/robot_0/sim/change_robot_location robobo_ros2_interfaces/srv/ChangeRobotLocation "{position: {x: 1.0, y: 0.0, z: 2.0}, rotation: {x: 0.0, y: 90.0, z: 0.0}}"

# Reset simulation scene
ros2 service call /robobo/robot_0/sim/reset_simulation robobo_ros2_interfaces/srv/ResetSimulation "{}"
```

---

## Docker Environment (pc-robobo)

For convenience and rapid setup, a pre-configured Docker environment package is available:

📦 **[Download pc-robobo-docker.zip](https://raw.githubusercontent.com/wiki/mintforpeople/robobo-programming/pc-robobo-docker.zip)** *(also available locally in the repository root: [pc-robobo-docker.zip](pc-robobo-docker.zip))*

This package provides ready-to-run Docker environments tailored for **Ubuntu**, **Windows**, and **macOS**, eliminating the need to install ROS 2 Jazzy or build packages locally on your host machine.

### What is Included?

* **Base System:** Ubuntu 24.04 with **ROS 2 Jazzy Desktop Full** (`rwthika/ros2:jazzy-desktop-full`).
* **Pre-compiled Robobo ROS 2 Packages:** The [robobo_ros2](https://github.com/rodrigo-mintin/robobo_ros2) repository is already cloned and built with `colcon` in `/opt/ros/robobo`. The workspace environment setup script (`/opt/ros/robobo/setup.bash`) is automatically sourced in every shell session.
* **Robotics & AI Stack:** Pre-installed Python libraries: `robobopy`, `robobopy_videostream`, `scipy`, `torch` (PyTorch CPU / CUDA), `stable-baselines3`, and `gymnasium`.
* **GUI & Graphics Acceleration:**
  * **Ubuntu:** Configured with Xwayland / X11 display forwarding using secure per-session `MIT-MAGIC-COOKIE-1` cookies. Automatic hardware acceleration detection (`/dev/dri` for Intel/AMD and `docker-compose.nvidia.yml` for NVIDIA GPUs via NVIDIA Container Toolkit).
  * **Windows:** PowerShell automation scripts (`start.ps1`, `build.ps1`, `terminal.ps1`) with display forwarding support (WSLg / VcXsrv) and optional NVIDIA GPU acceleration.
  * **macOS:** XQuartz display forwarding integration.
* **Persistent Workspace:** The folder `docker-ros/ws` in each OS directory is mounted to `/docker-ros/ws` inside the container. Any packages or code you place here persist on your host machine across container restarts.

### Directory Structure of `pc-robobo-docker.zip`

```
pc-robobo/
├── Ubuntu/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── docker-compose.gpu.yml
│   ├── docker-compose.nvidia.yml
│   ├── build.sh
│   ├── start.sh
│   ├── terminal.sh
│   ├── README.md
│   └── docker-ros/ws/src/
├── Windows/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── docker-compose.nvidia.yml
│   ├── build.ps1
│   ├── start.ps1
│   ├── terminal.ps1
│   ├── README.md
│   └── docker-ros/ws/src/
└── macOS/
    ├── Dockerfile
    ├── docker-compose.yml
    ├── build.sh
    ├── start.sh
    ├── terminal.sh
    ├── README.md
    └── docker-ros/ws/src/
```

### Quickstart Guide

1. **Extract the archive:**
   Download and unzip `pc-robobo-docker.zip` into your working folder.

2. **Open a terminal in your OS directory:**
   - **Ubuntu:** `cd pc-robobo/Ubuntu`
   - **Windows:** Open PowerShell and navigate to `pc-robobo\Windows`
   - **macOS:** `cd pc-robobo/macOS`

3. **Build the container image:**
   - **Ubuntu / macOS:**
     ```bash
     chmod +x build.sh start.sh terminal.sh
     ./build.sh
     ```
     *(Use `./build.sh --robobo` to rebuild the `robobo_ros2` layer or `./build.sh --all` to refresh all dependencies)*
   - **Windows:**
     ```powershell
     .\build.ps1
     ```

4. **Start the container:**
   - **Ubuntu / macOS:** `./start.sh`
   - **Windows:** `.\start.ps1`

5. **Open a shell inside the container:**
   - **Ubuntu / macOS:** `./terminal.sh`
   - **Windows:** `.\terminal.ps1`

6. **Connect to your Robobo:**
   From the container bash shell, launch the virtual node:
   * **Targeting Unity RoboboSim running on the host OS:**
     ```bash
     ros2 run robobo_ros2 robobo_container --ros-args -p ip:=host.docker.internal
     ```
     *(Inside Docker, `host.docker.internal` routes network traffic directly to the host machine running the simulator)*
   * **Targeting a physical Robobo on your local network:**
     ```bash
     ros2 run robobo_ros2 robobo_container --ros-args -p ip:=<DEVICE_IP>
     ```

7. **Stop the container:**
   When finished, shut down the container from your host OS:
   ```bash
   docker compose down
   ```

---

## Interacting with the Robot via CLI

Once `robobo_container` is running, you can explore the available topics, services, and actions:

### List available interfaces:
```bash
# List all active topics
ros2 topic list

# List all available services
ros2 service list

# List all available actions
ros2 action list
```

### Examples:

1. **Drive the robot with continuous velocity (`cmd_vel`):**
   ```bash
   ros2 topic pub --rate 10 /robobo/robot_0/base/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.1}, angular: {z: 0.0}}"
   ```

2. **Change base LED color:**
   ```bash
   ros2 service call /robobo/robot_0/base/set_led robobo_ros2_interfaces/srv/SetLed "{led: 'All', color: 'BLUE'}"
   ```

3. **Make the robot speak:**
   ```bash
   ros2 service call /robobo/robot_0/smartphone/say_text robobo_ros2_interfaces/srv/SayText "{text: 'Hello from ROS 2', wait: true}"
   ```

4. **Execute an action to move wheels for a specific duration:**
   ```bash
   ros2 action send_goal /robobo/robot_0/base/move_wheels_time robobo_ros2_interfaces/action/MoveWheelsTime "{right_speed: 40.0, left_speed: 40.0, time: 2.5}"
   ```

---

## Next Steps

- **Sensor Topics Reference:** See [Robobo ROS 2 Topics and Sensors](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Sensors-ROS2) for full details on all sensor streams.
- **Services & Actions Reference:** See [Robobo ROS 2 Services and Actions](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Services-ROS2) for complete documentation on actuation and control.
- **Smartphone App Setup:** See [Robobo Android Setup](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Developer-ROS2-Android).
