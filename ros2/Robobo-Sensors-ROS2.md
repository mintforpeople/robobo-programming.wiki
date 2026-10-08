# Robobo ROS 2 Topics and Sensors

In the [robobo_ros2](https://github.com/rodrigo-mintin/robobo_ros2) architecture, robot sensory data and streaming state are published as ROS 2 topics. Topics are structured hierarchically under the robot's namespace according to whether they originate from the **Robobo robotic base** (`ROB`) or the **smartphone / device modules**.

---

## Namespace Organization

All topics use the prefix:
```
/robobo/robot_<robot_name>/base/...
/robobo/robot_<robot_name>/smartphone/...
/robobo/robot_<robot_name>/sim/...
```
*(Global simulation environment topics for object tracking are also mirrored under `/robobo_sim/...`)*.

Where `<robot_name>` is configured via the `robot_name` parameter (defaults to `'0'`). In the descriptions below, default topic paths assume `robot_name = '0'`.

---

## Quick Reference Summary

### Base Topics (`/robobo/robot_<name>/base/...`)

| Topic Name | Message Type | Purpose / Description |
|---|---|---|
| `/cmd_vel` | `geometry_msgs/msg/Twist` | **[Subscribed]** Velocity control for differential drive base (linear x, angular z). Includes safety timeout watchdog. |
| `/odom` | `nav_msgs/msg/Odometry` | Wheel odometry publishing pose (x, y, yaw) and velocity calculated from encoders. |
| `TF` | `tf2_ros` Broadcast | Transform from `odom` to `base_footprint`. |
| `/battery` | `std_msgs/msg/Int32` | Robotic base battery charge level (percentage 0–100%). |
| `/ir` | `std_msgs/msg/Int32MultiArray` | Array containing all 8 IR distance readings simultaneously. |
| `/ir/<sensor>` | `std_msgs/msg/Int32` | Individual raw IR sensor reading for each of the 8 sensors. |
| `/irs/<sensor>/range` | `sensor_msgs/msg/Range` | Standard ROS 2 Range message for each individual IR sensor. |
| `/pan/position` | `std_msgs/msg/Int32` | Current pan motor position angle in degrees. |
| `/tilt/position` | `std_msgs/msg/Int32` | Current tilt motor position angle in degrees. |
| `/wheel/left/position` | `std_msgs/msg/Int32` | Left wheel encoder ticks / degrees. |
| `/wheel/right/position` | `std_msgs/msg/Int32` | Right wheel encoder ticks / degrees. |
| `/wheel/left/speed` | `std_msgs/msg/Int32` | Current left wheel speed value. |
| `/wheel/right/speed` | `std_msgs/msg/Int32` | Current right wheel speed value. |

### Smartphone Topics (`/robobo/robot_<name>/smartphone/...`)

| Topic Name | Message Type | Purpose / Description |
|---|---|---|
| `/battery` | `std_msgs/msg/Float32` | Smartphone battery level (0.0–100.0%). |
| `/imu` | `sensor_msgs/msg/Imu` | Standard ROS 2 IMU message (orientation quaternion and linear acceleration in `base_link` frame). |
| `/illuminance` | `std_msgs/msg/Float32` | Ambient light sensor reading in Lux units. |
| `/ambient_noise` | `std_msgs/msg/Float32` | Ambient sound / noise level (Sound Pressure Level in dB). |
| `/detected_note` | `robobo_ros2_interfaces/msg/DetectedNote` | Musical note detected by the microphone (`note`, `duration`). |
| `/camera/image_raw` | `sensor_msgs/msg/Image` | Live camera video feed frame (BGR8 encoding, frame `camera_link`). |
| `/camera/camera_info` | `sensor_msgs/msg/CameraInfo` | Camera intrinsic calibration metadata. |
| `/qr` | `robobo_ros2_interfaces/msg/QR` | Detected QR code information (`id`, coordinates, distance, corner points). |
| `/aruco` | `robobo_ros2_interfaces/msg/ArucoArray` | Array of detected ArUco marker tags (`id`, corner points, translation, rotation). |
| `/color_blobs` | `robobo_ros2_interfaces/msg/BlobArray` | Array of detected color blobs (`color`, `x`, `y`, `size`). |
| `/detected_object` | `robobo_ros2_interfaces/msg/DetectedObject` | Real-time object recognition (`label`, `confidence`, bounding box `x`, `y`, `width`, `height`). |
| `/tap` | `robobo_ros2_interfaces/msg/Tap` | Touchscreen tap event (`x`, `y`, `zone`). |
| `/fling` | `robobo_ros2_interfaces/msg/Fling` | Touchscreen fling/drag gesture event (`angle`, `distance`, `time`). |

### Simulation Topics (`/robobo/robot_<name>/sim/...` & `/robobo_sim/...`)

| Topic Name | Message Type | Purpose / Description |
|---|---|---|
| `/robot_location` | `robobo_ros2_interfaces/msg/RobotLocation` | Global simulator location: robot ID, position `(x, y, z)` and Euler orientation `(pitch, yaw, roll)` in degrees. |
| `/location` | `robobo_ros2_interfaces/msg/RobotLocation` | Alias of `/robot_location`. |
| `/pose` | `geometry_msgs/msg/Pose` | Standard ROS 2 3D Pose with position `(x, y, z)` and orientation quaternion `(x, y, z, w)` converted from Euler degrees. |
| `/objects`<br>`/robobo_sim/objects` | `robobo_ros2_interfaces/msg/SimObjectArray` | Array of simulation objects currently present in the RoboboSim environment. |
| `/object`<br>`/robobo_sim/object` | `robobo_ros2_interfaces/msg/SimObject` | Individual simulation object message (`object_id`, `position`, `rotation`, `pose`). |

---

## Base Topics in Detail

### `/cmd_vel`
* **Topic:** `/robobo/robot_<name>/base/cmd_vel`
* **Type:** `geometry_msgs/msg/Twist`
* **Direction:** Subscribed by `robobo_base_node`
* **Description:** Standard differential drive velocity command. Converts `linear.x` (m/s) and `angular.z` (rad/s) into left and right wheel speeds using the robot kinematic parameters (`wheel_radius`, `track_width`, `max_wheel_rad_s`).
* **Watchdog:** If no `cmd_vel` message is received within `cmd_vel_timeout` seconds (default `0.5`s), the robot automatically stops its motors for safety.

---

### `/odom` & TF Broadcast
* **Topic:** `/robobo/robot_<name>/base/odom`
* **Type:** `nav_msgs/msg/Odometry`
* **Description:** Calculated from the left and right wheel encoder displacements. Publishes current robot 2D pose $(x, y, \text{yaw})$, linear velocity $v_x$, and angular velocity $\omega_z$.
* **Frames:**
  - `header.frame_id`: `odom` (configurable via parameter `odom_frame_id`)
  - `child_frame_id`: `base_footprint` (configurable via parameter `base_frame_id`)
* **TF:** When `publish_tf` is `true`, a dynamic transform `odom` $\rightarrow$ `base_footprint` is broadcast via `tf2_ros`.

---

### `/battery` (Base)
* **Topic:** `/robobo/robot_<name>/base/battery`
* **Type:** `std_msgs/msg/Int32`
* **Description:** Current battery percentage of the Robobo robotic base (0 to 100%).

---

### `/pan/position` and `/tilt/position`
* **Topics:** 
  - `/robobo/robot_<name>/base/pan/position`
  - `/robobo/robot_<name>/base/tilt/position`
* **Type:** `std_msgs/msg/Int32`
* **Description:** Current angular position of the pan and tilt mechanisms in degrees.

---

### `/wheel/left/position`, `/wheel/right/position`, `/wheel/left/speed`, `/wheel/right/speed`
* **Topics:**
  - `/robobo/robot_<name>/base/wheel/left/position` (`std_msgs/msg/Int32`)
  - `/robobo/robot_<name>/base/wheel/right/position` (`std_msgs/msg/Int32`)
  - `/robobo/robot_<name>/base/wheel/left/speed` (`std_msgs/msg/Int32`)
  - `/robobo/robot_<name>/base/wheel/right/speed` (`std_msgs/msg/Int32`)
* **Description:** Wheel encoder positions (cumulative degrees/ticks) and current speed values. Encoders increase when moving forward and decrease when moving backwards.

---

### Infrared (IR) Distance Sensors

Robobo has 8 infrared distance sensors: 5 located in the front and 3 in the back.

```
                  [ FrontC ]
         [ FrontL ]        [ FrontR ]
    [ FrontLL ]                [ FrontRR ]
    +------------------------------------+
    |                                    |
    |            ROBOBO BASE             |
    |                                    |
    +------------------------------------+
         [ BackL ]          [ BackR ]
                  [ BackC ]
```

Sensors are identified as:
* Front sensors: `frontll`, `frontl`, `frontc`, `frontr`, `frontrr`
* Back sensors: `backl`, `backc`, `backr`

#### 1. Full Array Topic (`/ir`)
* **Topic:** `/robobo/robot_<name>/base/ir`
* **Type:** `std_msgs/msg/Int32MultiArray`
* **Description:** Contains an 8-integer array in order: `[FrontLL, FrontL, FrontC, FrontR, FrontRR, BackL, BackC, BackR]`.

#### 2. Individual Raw Sensor Topics (`/ir/<sensor>`)
* **Topic:** `/robobo/robot_<name>/base/ir/<sensor>` (e.g. `/robobo/robot_0/base/ir/frontc`)
* **Type:** `std_msgs/msg/Int32`
* **Description:** Raw proximity reading from the specific sensor.

#### 3. Standard ROS 2 Range Topics (`/irs/<sensor>/range`)
* **Topic:** `/robobo/robot_<name>/base/irs/<sensor>/range` (e.g. `/robobo/robot_0/base/irs/frontc/range`)
* **Type:** `sensor_msgs/msg/Range`
* **Description:** Standard ROS 2 distance measurement in meters.
  - `radiation_type`: `Range.INFRARED` (1)
  - `field_of_view`: 0.26 rad
  - `min_range`: 0.02 m (2 cm)
  - `max_range`: 0.40 m (40 cm)
  - `range`: Detected distance in meters (or `inf` when no obstacle is detected)
  - `header.frame_id`: `ir_<sensor>_link`

---

## Smartphone Topics in Detail

### `/battery` (Smartphone)
* **Topic:** `/robobo/robot_<name>/smartphone/battery`
* **Type:** `std_msgs/msg/Float32`
* **Description:** Battery level percentage of the connected smartphone (0.0 to 100.0%).

---

### `/imu`
* **Topic:** `/robobo/robot_<name>/smartphone/imu`
* **Type:** `sensor_msgs/msg/Imu`
* **Description:** Orientation and linear acceleration measured by the smartphone sensors.
  - `orientation`: Quaternion (`x`, `y`, `z`, `w`) computed from smartphone yaw, pitch, and roll.
  - `linear_acceleration`: 3-axis linear acceleration in $\text{m/s}^2$ (`x`, `y`, `z`).
  - `header.frame_id`: `base_link`

---

### `/illuminance`
* **Topic:** `/robobo/robot_<name>/smartphone/illuminance`
* **Type:** `std_msgs/msg/Float32`
* **Description:** Ambient brightness level measured by the smartphone light sensor in Lux.

---

### `/ambient_noise` & `/detected_note`
* **Topics:**
  - `/robobo/robot_<name>/smartphone/ambient_noise` (`std_msgs/msg/Float32`): Ambient sound level in decibels (dB SPL).
  - `/robobo/robot_<name>/smartphone/detected_note` (`robobo_ros2_interfaces/msg/DetectedNote`):
    ```
    string note      # Musical note name (e.g. "A4", "C5")
    int32 duration   # Duration of the note in milliseconds
    ```

---

### `/camera/image_raw` & `/camera/camera_info`
* **Topics:**
  - `/robobo/robot_<name>/smartphone/camera/image_raw` (`sensor_msgs/msg/Image`)
  - `/robobo/robot_<name>/smartphone/camera/camera_info` (`sensor_msgs/msg/CameraInfo`)
* **Description:** Video stream captured from the active smartphone camera via `robobopy_videostream`.
  - `encoding`: `bgr8`
  - `header.frame_id`: `camera_link`
  - Compatible with standard tools like `rviz2`, `rqt_image_view`, and `cv_bridge`.

---

### `/qr`
* **Topic:** `/robobo/robot_<name>/smartphone/qr`
* **Type:** `robobo_ros2_interfaces/msg/QR`
* **Fields:**
  ```
  string id                   # Decoded QR code text payload
  float32 x                   # Normalized horizontal position in image (-1.0 to 1.0)
  float32 y                   # Normalized vertical position in image (-1.0 to 1.0)
  float32 distance            # Estimated distance to QR code
  geometry_msgs/Point p1      # Corner coordinate 1
  geometry_msgs/Point p2      # Corner coordinate 2
  geometry_msgs/Point p3      # Corner coordinate 3
  builtin_interfaces/Time stamp
  ```

---

### `/aruco`
* **Topic:** `/robobo/robot_<name>/smartphone/aruco`
* **Type:** `robobo_ros2_interfaces/msg/ArucoArray`
* **Fields:**
  ```
  ArucoTag[] tags
  ```
  Each `ArucoTag` message contains:
  ```
  int32 id                          # Tag identifier
  geometry_msgs/Point cor1          # Corner 1 (x, y)
  geometry_msgs/Point cor2          # Corner 2 (x, y)
  geometry_msgs/Point cor3          # Corner 3 (x, y)
  geometry_msgs/Point cor4          # Corner 4 (x, y)
  geometry_msgs/Point translation   # 3D translation vector (tvecs)
  geometry_msgs/Point rotation      # 3D rotation vector (rvecs)
  builtin_interfaces/Time stamp
  ```

---

### `/color_blobs`
* **Topic:** `/robobo/robot_<name>/smartphone/color_blobs`
* **Type:** `robobo_ros2_interfaces/msg/BlobArray`
* **Fields:**
  ```
  Blob[] blobs
  ```
  Each `Blob` message contains:
  ```
  string color              # Detected color ("red", "green", "blue", "custom")
  float32 x                 # Horizontal center position
  float32 y                 # Vertical center position
  float32 size              # Blob area/size
  int64 frame_timestamp
  int64 status_timestamp
  ```

---

### `/detected_object`
* **Topic:** `/robobo/robot_<name>/smartphone/detected_object`
* **Type:** `robobo_ros2_interfaces/msg/DetectedObject`
* **Fields:**
  ```
  int32 x               # Top-left corner X coordinate
  int32 y               # Top-left corner Y coordinate
  int32 width           # Bounding box width
  int32 height          # Bounding box height
  float32 confidence    # Detection confidence score (0.0 to 1.0)
  string label          # Classified object label (e.g. "person", "bottle")
  int64 timestamp
  ```

---

### `/tap` & `/fling`
* **Topics:**
  - `/robobo/robot_<name>/smartphone/tap` (`robobo_ros2_interfaces/msg/Tap`):
    ```
    int32 x         # Tap X coordinate
    int32 y         # Tap Y coordinate
    string zone     # Screen region / zone
    ```
  - `/robobo/robot_<name>/smartphone/fling` (`robobo_ros2_interfaces/msg/Fling`):
    ```
    int32 angle     # Angle of fling gesture (0–360 degrees)
    int32 distance  # Length of fling in pixels
    int32 time      # Duration of gesture in milliseconds
    ```

---

## Simulation Topics in Detail (RoboboSim)

When the `sim` module is active (enabled by default in `robobo_container`), the virtual node instantiates a `SimNode` that communicates over WebSocket with a running [RoboboSim](https://github.com/mintforpeople/robobosim.py) Unity instance (port `50505`).

RoboboSim publishes the ground truth 3D spatial location of the simulated robot and interactive scene objects in Unity world coordinates. Location updates are emitted whenever an event is received from the simulator, backed by a periodic timer controlled by the `frequency` parameter (default: `10.0` Hz).

### `/robot_location` & `/location`
* **Topic:**
  - `/robobo/robot_<name>/sim/robot_location`
  - `/robobo/robot_<name>/sim/location` (alias)
* **Type:** `robobo_ros2_interfaces/msg/RobotLocation`
* **Definition:**
  ```
  int32 id                          # Robot ID in the simulator
  geometry_msgs/Point position      # Position coordinates in meters (x, y, z)
  geometry_msgs/Point rotation      # Euler angles in degrees (x=pitch, y=yaw, z=roll)
  ```
* **Description:** Provides the global 3D coordinates and Euler orientation of the robot in the simulated environment.

---

### `/pose`
* **Topic:** `/robobo/robot_<name>/sim/pose`
* **Type:** `geometry_msgs/msg/Pose`
* **Definition:**
  ```
  geometry_msgs/Point position          # Position coordinates (x, y, z)
  geometry_msgs/Quaternion orientation  # Normalized orientation quaternion (x, y, z, w)
  ```
* **Description:** Standard ROS 2 pose representation. The Euler angles received from RoboboSim are automatically converted into a normalized quaternion ($\text{pitch}=\text{rot.x}$, $\text{yaw}=\text{rot.y}$, $\text{roll}=\text{rot.z}$). This allows seamless interoperability with standard ROS 2 navigation stacks, mapping tools, and RViz visualization.

---

### `/sim/objects` & `/robobo_sim/objects`
* **Topics:**
  - `/robobo/robot_<name>/sim/objects`
  - `/robobo_sim/objects` (global alias)
* **Type:** `robobo_ros2_interfaces/msg/SimObjectArray`
* **Description:** Aggregated array of all interactive simulation objects detected in the RoboboSim environment.
* **Fields:**
  ```
  SimObject[] objects
  ```
  Each `SimObject` message contains:
  ```
  string object_id              # Unique object identifier (e.g., "box_1", "cylinder_2")
  geometry_msgs/Point position  # Translation coordinates (x, y, z)
  geometry_msgs/Point rotation  # Euler rotation angles in degrees
  geometry_msgs/Pose pose       # Standard ROS 2 Pose (Point position + Quaternion orientation)
  ```

---

### `/sim/object` & `/robobo_sim/object`
* **Topics:**
  - `/robobo/robot_<name>/sim/object`
  - `/robobo_sim/object` (global alias)
* **Type:** `robobo_ros2_interfaces/msg/SimObject`
* **Description:** Publishes individual simulation object updates as they are received from the RoboboSim WebSocket stream.

---

## Exploring Topics via CLI

With the container node running, use standard ROS 2 CLI commands:

```bash
# Print all published topics
ros2 topic list

# Echo odometry updates
ros2 topic echo /robobo/robot_0/base/odom

# Monitor camera image publication rate
ros2 topic hz /robobo/robot_0/smartphone/camera/image_raw

# Inspect IR range messages
ros2 topic echo /robobo/robot_0/base/irs/frontc/range

# Echo simulated robot location
ros2 topic echo /robobo/robot_0/sim/robot_location

# Echo simulated standard Pose
ros2 topic echo /robobo/robot_0/sim/pose

# Inspect all simulated objects in the scene
ros2 topic echo /robobo_sim/objects
```