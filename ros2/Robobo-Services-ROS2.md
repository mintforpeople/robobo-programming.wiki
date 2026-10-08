# Robobo ROS 2 Services and Actions

In [robobo_ros2](https://github.com/rodrigo-mintin/robobo_ros2), robot actuation and control are exposed through **ROS 2 Services** and **ROS 2 Actions**.

* **Services** are synchronous request/response interfaces suitable for quick configuration, parameter updates, or immediate actions.
* **Actions** are asynchronous, goal-oriented interfaces suited for longer-duration robot movements. They provide continuous feedback (e.g. progress percentage, elapsed time, current angle), support preemptive cancellation, and report final success status.

---

## Namespace Organization

All services and actions are structured under the robot's namespace:
```
/robobo/robot_<robot_name>/base/...
/robobo/robot_<robot_name>/smartphone/...
/robobo/robot_<robot_name>/sim/...
```
*(Global simulation environment services for object manipulation are also accessible directly under `/robobo_sim/...`)*.
*(Default assumes `<robot_name>` is `'0'`)*.

---

## Quick Reference Summary

### Base Services (`/robobo/robot_<name>/base/...`)

| Service Name | Type | Description |
|---|---|---|
| `/set_led` | `robobo_ros2_interfaces/srv/SetLed` | Sets color of specific or all base LEDs. |
| `/move_pan` | `robobo_ros2_interfaces/srv/MovePan` | Commands pan motor to target angle at specified speed. |
| `/move_tilt` | `robobo_ros2_interfaces/srv/MoveTilt` | Commands tilt motor to target angle at specified speed. |
| `/move_wheels` | `robobo_ros2_interfaces/srv/MoveWheels` | Commands continuous left and right wheel speeds. |
| `/move_wheels_time` | `robobo_ros2_interfaces/srv/MoveWheelsTime` | Commands timed wheel movement for a duration (blocking). |
| `/move_wheels_degrees` | `robobo_ros2_interfaces/srv/MoveWheelsDegrees` | Rotates a specific wheel by target degrees at a speed. |
| `/stop_wheels` | `robobo_ros2_interfaces/srv/StopWheels` | Immediately stops both wheel motors. |
| `/reset_wheel_encoders` | `robobo_ros2_interfaces/srv/ResetWheelEncoders` | Resets wheel encoder positions to zero. |

### Base Actions (`/robobo/robot_<name>/base/...`)

| Action Name | Type | Description |
|---|---|---|
| `/move_wheels_time` | `robobo_ros2_interfaces/action/MoveWheelsTime` | Asynchronous timed wheel movement with progress and time elapsed feedback. |
| `/move_pan` | `robobo_ros2_interfaces/action/MovePan` | Asynchronous pan movement with current angle and progress feedback. |
| `/move_tilt` | `robobo_ros2_interfaces/action/MoveTilt` | Asynchronous tilt movement with current angle and progress feedback. |

### Smartphone Services (`/robobo/robot_<name>/smartphone/...`)

| Service Name | Type | Description |
|---|---|---|
| `/set_emotion` | `robobo_ros2_interfaces/srv/SetEmotion` | Sets the emotional expression on the screen. |
| `/play_sound` | `robobo_ros2_interfaces/srv/PlaySound` | Plays a predefined sound effect. |
| `/play_note` | `robobo_ros2_interfaces/srv/PlayNote` | Plays a musical note by frequency/index and duration. |
| `/say_text` | `robobo_ros2_interfaces/srv/SayText` | Uses Text-to-Speech (TTS) to speak a phrase. |
| `/camera/set_camera` | `robobo_ros2_interfaces/srv/SetCamera` | Switches between `'front'` and `'back'` cameras. |
| `/camera/start_camera` | `robobo_ros2_interfaces/srv/StartCamera` | Starts camera streaming. |
| `/camera/stop_camera` | `robobo_ros2_interfaces/srv/StopCamera` | Stops camera streaming. |
| `/set_active_color_blobs` | `robobo_ros2_interfaces/srv/SetActiveColorBlobs` | Enables or disables tracking for red, green, blue, and custom blobs. |
| `/reset_color_blobs` | `robobo_ros2_interfaces/srv/ResetColorBlobs` | Resets the color blob detector. |
| `/start_object_recognition` | `robobo_ros2_interfaces/srv/StartObjectRecognition` | Activates real-time object classification. |
| `/stop_object_recognition` | `robobo_ros2_interfaces/srv/StopObjectRecognition` | Deactivates object classification. |
| `/reset_tap_sensor` | `robobo_ros2_interfaces/srv/ResetTapSensor` | Clears last detected tap event. |
| `/reset_fling_sensor` | `robobo_ros2_interfaces/srv/ResetFlingSensor` | Clears last detected fling gesture. |

### Simulation Services (`/robobo/robot_<name>/sim/...` & `/robobo_sim/...`)

| Service Name | Type | Description |
|---|---|---|
| `/change_robot_location` | `robobo_ros2_interfaces/srv/ChangeRobotLocation` | Repositions and rotates the robot in RoboboSim world coordinates. |
| `/set_robot_location` | `robobo_ros2_interfaces/srv/SetRobotLocation` | Alias for `change_robot_location`. |
| `/reset_simulation` | `robobo_ros2_interfaces/srv/ResetSimulation` | Resets the simulation scene in RoboboSim to its initial state. |
| `/get_objects`<br>`/robobo_sim/get_objects` | `robobo_ros2_interfaces/srv/GetSimObjects` | Retrieves the list of known object IDs in the RoboboSim environment. |
| `/get_object_location`<br>`/robobo_sim/get_object_location` | `robobo_ros2_interfaces/srv/GetSimObjectLocation` | Retrieves position, rotation, and Pose of a simulation object by ID. |
| `/set_object_location`<br>`/robobo_sim/set_object_location` | `robobo_ros2_interfaces/srv/SetSimObjectLocation` | Repositions and rotates a simulation object by ID using raw coordinates or Pose. |

---

## Base Services in Detail

### 1. `/set_led`
* **Path:** `/robobo/robot_<name>/base/set_led`
* **Type:** `robobo_ros2_interfaces/srv/SetLed`
* **Definition:**
  ```
  string color      # Target color name
  string led        # Target LED identifier
  ---
  bool success      # True if accepted
  string message    # Status message
  ```
* **Valid `led` values:** `'All'`, `'Front-C'`, `'Front-R'`, `'Front-L'`, `'Front-RR'`, `'Front-LL'`, `'Back-C'`, `'Back-R'`, `'Back-L'`.
* **Valid `color` values:** `'white'`, `'red'`, `'blue'`, `'cyan'`, `'magenta'`, `'yellow'`, `'green'`, `'orange'`, `'off'`.

**CLI Example:**
```bash
ros2 service call /robobo/robot_0/base/set_led robobo_ros2_interfaces/srv/SetLed "{led: 'Front-C', color: 'RED'}"
```

---

### 2. `/move_pan` & `/move_tilt`
* **Paths:**
  - `/robobo/robot_<name>/base/move_pan` (`robobo_ros2_interfaces/srv/MovePan`)
  - `/robobo/robot_<name>/base/move_tilt` (`robobo_ros2_interfaces/srv/MoveTilt`)
* **MovePan Definition:**
  ```
  int32 angle       # Pan angle
  int32 speed       # Speed (1–100, default 50)
  ---
  bool success
  ```
* **MoveTilt Definition:**
  ```
  float32 angle     # Tilt angle
  float32 speed     # Speed (1–100, default 50)
  ---
  bool success
  ```

**CLI Example:**
```bash
ros2 service call /robobo/robot_0/base/move_pan robobo_ros2_interfaces/srv/MovePan "{angle: 45, speed: 30}"
ros2 service call /robobo/robot_0/base/move_tilt robobo_ros2_interfaces/srv/MoveTilt "{angle: 20.0, speed: 25.0}"
```

---

### 3. `/move_wheels`
* **Path:** `/robobo/robot_<name>/base/move_wheels`
* **Type:** `robobo_ros2_interfaces/srv/MoveWheels`
* **Definition:**
  ```
  float32 right_speed   # Right wheel speed (-100.0 to 100.0)
  float32 left_speed    # Left wheel speed (-100.0 to 100.0)
  ---
  bool success
  ```

**CLI Example:**
```bash
ros2 service call /robobo/robot_0/base/move_wheels robobo_ros2_interfaces/srv/MoveWheels "{right_speed: 30.0, left_speed: 30.0}"
```

---

### 4. `/move_wheels_time`
* **Path:** `/robobo/robot_<name>/base/move_wheels_time`
* **Type:** `robobo_ros2_interfaces/srv/MoveWheelsTime`
* **Definition:**
  ```
  float32 right_speed   # Right wheel speed (-100.0 to 100.0)
  float32 left_speed    # Left wheel speed (-100.0 to 100.0)
  float32 time          # Duration in seconds
  ---
  bool success
  ```

---

### 5. `/move_wheels_degrees`
* **Path:** `/robobo/robot_<name>/base/move_wheels_degrees`
* **Type:** `robobo_ros2_interfaces/srv/MoveWheelsDegrees`
* **Definition:**
  ```
  string wheel      # 'L' (Left) or 'R' (Right)
  float32 speed     # Movement speed (1.0 to 100.0)
  float32 degrees   # Number of degrees to rotate
  ---
  bool success
  ```

**CLI Example:**
```bash
ros2 service call /robobo/robot_0/base/move_wheels_degrees robobo_ros2_interfaces/srv/MoveWheelsDegrees "{wheel: 'R', speed: 20.0, degrees: 360.0}"
```

---

### 6. `/stop_wheels`
* **Path:** `/robobo/robot_<name>/base/stop_wheels`
* **Type:** `robobo_ros2_interfaces/srv/StopWheels`
* **Definition:**
  ```
  ---
  bool success
  ```

---

### 7. `/reset_wheel_encoders`
* **Path:** `/robobo/robot_<name>/base/reset_wheel_encoders`
* **Type:** `robobo_ros2_interfaces/srv/ResetWheelEncoders`
* **Definition:**
  ```
  ---
  bool success
  ```

---

## Base Actions in Detail

Actions provide asynchronous execution, live progress feedback, and can be cancelled at any point during motion.

### 1. `/move_wheels_time`
* **Path:** `/robobo/robot_<name>/base/move_wheels_time`
* **Type:** `robobo_ros2_interfaces/action/MoveWheelsTime`
* **Definition:**
  ```
  # Goal
  float32 right_speed
  float32 left_speed
  float32 time              # Time in seconds
  ---
  # Result
  bool success
  ---
  # Feedback
  float32 progress          # Progress from 0.0 to 1.0
  float32 time_elapsed      # Time elapsed in seconds
  ```

**CLI Example:**
```bash
ros2 action send_goal --feedback /robobo/robot_0/base/move_wheels_time robobo_ros2_interfaces/action/MoveWheelsTime "{right_speed: 50.0, left_speed: 50.0, time: 3.0}"
```

---

### 2. `/move_pan`
* **Path:** `/robobo/robot_<name>/base/move_pan`
* **Type:** `robobo_ros2_interfaces/action/MovePan`
* **Definition:**
  ```
  # Goal
  float32 angle             # Target angle in degrees
  float32 speed             # Motor speed (1.0 to 100.0)
  ---
  # Result
  bool success
  ---
  # Feedback
  float32 current_angle     # Current motor position in degrees
  float32 progress          # Progress from 0.0 to 1.0
  ```

**CLI Example:**
```bash
ros2 action send_goal --feedback /robobo/robot_0/base/move_pan robobo_ros2_interfaces/action/MovePan "{angle: 90.0, speed: 30.0}"
```

---

### 3. `/move_tilt`
* **Path:** `/robobo/robot_<name>/base/move_tilt`
* **Type:** `robobo_ros2_interfaces/action/MoveTilt`
* **Definition:**
  ```
  # Goal
  float32 angle             # Target angle in degrees
  float32 speed             # Motor speed (1.0 to 100.0)
  ---
  # Result
  bool success
  ---
  # Feedback
  float32 current_angle     # Current motor position in degrees
  float32 progress          # Progress from 0.0 to 1.0
  ```

**CLI Example:**
```bash
ros2 action send_goal --feedback /robobo/robot_0/base/move_tilt robobo_ros2_interfaces/action/MoveTilt "{angle: 30.0, speed: 20.0}"
```

---

## Smartphone Services in Detail

### 1. `/set_emotion`
* **Path:** `/robobo/robot_<name>/smartphone/set_emotion`
* **Type:** `robobo_ros2_interfaces/srv/SetEmotion`
* **Definition:**
  ```
  string emotion
  ---
  bool success
  ```
* **Supported values:** `'happy'`, `'laughing'`, `'sad'`, `'angry'`, `'surprised'`, `'normal'`.

---

### 2. `/play_sound`
* **Path:** `/robobo/robot_<name>/smartphone/play_sound`
* **Type:** `robobo_ros2_interfaces/srv/PlaySound`
* **Definition:**
  ```
  string sound
  ---
  bool success
  ```
* **Supported values:** `'moan'`, `'purr'`, `'angry'`, `'approve'`, `'disapprove'`, `'discomfort'`, `'doubtful'`, `'laugh'`, `'likes'`, `'mumble'`, `'ouch'`, `'thinking'`, `'various'`.

---

### 3. `/play_note`
* **Path:** `/robobo/robot_<name>/smartphone/play_note`
* **Type:** `robobo_ros2_interfaces/srv/PlayNote`
* **Definition:**
  ```
  int32 note        # Frequency or MIDI note number
  float32 duration  # Duration in seconds
  bool wait         # Wait until playback finishes
  ---
  bool success
  ```

---

### 4. `/say_text`
* **Path:** `/robobo/robot_<name>/smartphone/say_text`
* **Type:** `robobo_ros2_interfaces/srv/SayText`
* **Definition:**
  ```
  string text       # Text to speak using TTS
  bool wait         # Wait until speech finishes
  ---
  bool success
  ```

**CLI Example:**
```bash
ros2 service call /robobo/robot_0/smartphone/say_text robobo_ros2_interfaces/srv/SayText "{text: 'Welcome to Robobo ROS 2', wait: true}"
```

---

### 5. Camera Services
* **`/camera/set_camera`** (`robobo_ros2_interfaces/srv/SetCamera`):
  ```
  string camera     # 'front' or 'back'
  ---
  bool success
  ```
* **`/camera/start_camera`** (`robobo_ros2_interfaces/srv/StartCamera`): Starts video streaming.
* **`/camera/stop_camera`** (`robobo_ros2_interfaces/srv/StopCamera`): Stops video streaming.

---

### 6. Vision & Sensor Control Services
* **`/set_active_color_blobs`** (`robobo_ros2_interfaces/srv/SetActiveColorBlobs`):
  ```
  bool red
  bool green
  bool blue
  bool custom
  ---
  bool success
  ```
* **`/reset_color_blobs`** (`robobo_ros2_interfaces/srv/ResetColorBlobs`): Clears blob tracking history.
* **`/start_object_recognition`** & **`/stop_object_recognition`**:
  Toggles the real-time object classification pipeline.
* **`/reset_tap_sensor`** & **`/reset_fling_sensor`**:
  Clears the buffered gesture detection values.

---

## Simulation Services in Detail (RoboboSim)

When connected to the [RoboboSim Unity Simulator](https://github.com/mintforpeople/robobo-programming/wiki/Unity) and the `sim` module is active (default in `robobo_container`), the virtual node provides services under `/robobo/robot_<name>/sim/...` (with global aliases under `/robobo_sim/...` for scene objects) to interact directly with the simulation world via [robobosim.py](https://github.com/mintforpeople/robobosim.py).

### 1. `/change_robot_location` & `/set_robot_location`
* **Paths:**
  - `/robobo/robot_<name>/sim/change_robot_location`
  - `/robobo/robot_<name>/sim/set_robot_location` (alias)
* **Type:** `robobo_ros2_interfaces/srv/ChangeRobotLocation` (and `robobo_ros2_interfaces/srv/SetRobotLocation`)
* **Definition:**
  ```
  geometry_msgs/Point position   # Target position (x, y, z in meters)
  geometry_msgs/Point rotation   # Target rotation in degrees (x=pitch, y=yaw, z=roll)
  ---
  bool success                   # True if repositioning succeeded
  ```
* **Description:** Immediately teleports and reorients the robot within the RoboboSim 3D world to the specified coordinates and Euler rotation angles.
* **CLI Example:**
  ```bash
  ros2 service call /robobo/robot_0/sim/change_robot_location robobo_ros2_interfaces/srv/ChangeRobotLocation "{position: {x: 1.0, y: 0.0, z: 2.0}, rotation: {x: 0.0, y: 90.0, z: 0.0}}"
  ```

---

### 2. `/reset_simulation`
* **Path:** `/robobo/robot_<name>/sim/reset_simulation`
* **Type:** `robobo_ros2_interfaces/srv/ResetSimulation`
* **Definition:**
  ```
  ---
  bool success                   # True if simulation scene was reset
  ```
* **Description:** Sends a simulation reset request over the RoboboSim WebSocket protocol. The current world scene, interacting objects, and robot are restored to their initial starting states.
* **CLI Example:**
  ```bash
  ros2 service call /robobo/robot_0/sim/reset_simulation robobo_ros2_interfaces/srv/ResetSimulation "{}"
  ```

---

### 3. `/get_objects`
* **Paths:**
  - `/robobo/robot_<name>/sim/get_objects`
  - `/robobo_sim/get_objects` (global alias)
* **Type:** `robobo_ros2_interfaces/srv/GetSimObjects`
* **Definition:**
  ```
  ---
  bool success
  string[] object_ids           # List of simulation object identifiers (e.g. ["box_1", "cylinder_2"])
  ```

**CLI Example:**
```bash
ros2 service call /robobo_sim/get_objects robobo_ros2_interfaces/srv/GetSimObjects "{}"
```

---

### 4. `/get_object_location`
* **Paths:**
  - `/robobo/robot_<name>/sim/get_object_location`
  - `/robobo_sim/get_object_location` (global alias)
* **Type:** `robobo_ros2_interfaces/srv/GetSimObjectLocation`
* **Definition:**
  ```
  string object_id              # Target object identifier
  ---
  bool success
  string message
  geometry_msgs/Point position  # Translation (x, y, z)
  geometry_msgs/Point rotation  # Euler rotation in degrees (rx, ry, rz)
  geometry_msgs/Pose pose       # Standard ROS 2 Pose (Point position + Quaternion orientation)
  ```

**CLI Example:**
```bash
ros2 service call /robobo_sim/get_object_location robobo_ros2_interfaces/srv/GetSimObjectLocation "{object_id: 'box_1'}"
```

---

### 5. `/set_object_location`
* **Paths:**
  - `/robobo/robot_<name>/sim/set_object_location`
  - `/robobo_sim/set_object_location` (global alias)
* **Type:** `robobo_ros2_interfaces/srv/SetSimObjectLocation`
* **Definition:**
  ```
  string object_id              # Target object identifier
  geometry_msgs/Point position  # Translation (x, y, z)
  geometry_msgs/Point rotation  # Euler rotation in degrees (rx, ry, rz)
  geometry_msgs/Pose pose       # Target Pose (Point + Quaternion)
  bool set_position             # Set to true to update position coordinates
  bool set_rotation             # Set to true to update rotation angles
  bool use_pose                 # Set to true to use 'pose' instead of 'position'/'rotation'
  ---
  bool success
  string message
  ```

**CLI Examples:**

Using raw position and Euler rotation:
```bash
ros2 service call /robobo_sim/set_object_location robobo_ros2_interfaces/srv/SetSimObjectLocation "{object_id: 'box_1', position: {x: 2.0, y: 0.5, z: 4.0}, rotation: {x: 0.0, y: 180.0, z: 0.0}, set_position: true, set_rotation: true, use_pose: false}"
```

Using a standard ROS 2 `Pose`:
```bash
ros2 service call /robobo_sim/set_object_location robobo_ros2_interfaces/srv/SetSimObjectLocation "{object_id: 'box_1', pose: {position: {x: 2.0, y: 0.5, z: 4.0}, orientation: {x: 0.0, y: 1.0, z: 0.0, w: 0.0}}, use_pose: true}"
```

---

## Python Programming Example

The following example demonstrates how to call a service (`SetLed`) and send an action goal (`MoveWheelsTime`) from a Python ROS 2 node, following the design in `sample_demo.py`:

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient

from robobo_ros2_interfaces.srv import SetLed
from robobo_ros2_interfaces.action import MoveWheelsTime

class RoboboCommander(Node):
    def __init__(self):
        super().__init__('robobo_commander')

        # 1. Service Client
        self.led_client = self.create_client(
            SetLed, '/robobo/robot_0/base/set_led'
        )
        while not self.led_client.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('Waiting for /set_led service...')

        # 2. Action Client
        self.wheels_action_client = ActionClient(
            self, MoveWheelsTime, '/robobo/robot_0/base/move_wheels_time'
        )
        while not self.wheels_action_client.wait_for_server(timeout_sec=1.0):
            self.get_logger().info('Waiting for /move_wheels_time action server...')

    def set_led(self, led='All', color='GREEN'):
        req = SetLed.Request()
        req.led = led
        req.color = color
        future = self.led_client.call_async(req)
        rclpy.spin_until_future_complete(self, future)
        return future.result()

    def move_timed(self, right_speed=40.0, left_speed=40.0, duration=2.0):
        goal = MoveWheelsTime.Goal()
        goal.right_speed = right_speed
        goal.left_speed = left_speed
        goal.time = duration

        send_future = self.wheels_action_client.send_goal_async(
            goal, feedback_callback=self.feedback_callback
        )
        rclpy.spin_until_future_complete(self, send_future)
        goal_handle = send_future.result()

        if not goal_handle.accepted:
            self.get_logger().error('Movement goal rejected')
            return False

        result_future = goal_handle.get_result_async()
        rclpy.spin_until_future_complete(self, result_future)
        return result_future.result().result.success

    def feedback_callback(self, feedback_msg):
        self.get_logger().info(f'Progress: {feedback_msg.feedback.progress * 100:.1f}%')

def main():
    rclpy.init()
    commander = RoboboCommander()
    commander.set_led('All', 'BLUE')
    commander.move_timed(50.0, 50.0, 2.0)
    commander.set_led('All', 'GREEN')
    commander.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```