# Robobo Android Setup for ROS 2

In the [robobo_ros2](https://github.com/rodrigo-mintin/robobo_ros2) ecosystem, an Android smartphone acts as the robot's sensory and interaction head, providing the camera, display, microphones, speakers, orientation sensors, and touch interface.

Rather than running an embedded ROS 2 DDS middleware stack directly on the smartphone, the smartphone runs the standard Robobo mobile app. The ROS 2 virtual nodes in `robobo_ros2` run natively on your workstation or robot computer and communicate with the smartphone over the local Wi-Fi network using the Robobo communication protocol.

---

## What You Need

1. **Robobo robotic base** (charged and powered on).
2. **Android smartphone** running Android 7.0 or higher.
3. **Wi-Fi network** to which both your computer and smartphone are connected (the network must allow direct communication between devices).
4. **Workstation or SBC** running ROS 2 with `robobo_ros2` installed.

---

## Step-by-Step Setup Guide

### 1. Install the Robobo App

Download and install the **Robobo** mobile app from Google Play:

* [Robobo on Google Play Store](https://play.google.com/store/apps/details?id=com.mytechia.robobo.app)

When launched for the first time, grant all requested permissions (Camera, Microphone, Storage, and Location / Nearby Devices for Bluetooth).

<p align="center">
  <img src="https://github.com/mintforpeople/robobo-programming/wiki/images/download_app.png" alt="Download Robobo app">
</p>

---

### 2. Pair the Robotic Base via Bluetooth

1. Turn on the Robobo robotic base by pressing the power button on its back. The LEDs on the front will light up red.
2. On your Android smartphone, open **Settings > Bluetooth**.
3. Enable Bluetooth and scan for nearby devices.
4. Select your Robobo base from the list (it will appear with a name corresponding to your base ID).
5. When prompted for a pairing PIN, enter **`1234`**.

<p align="center">
  <img src="https://github.com/mintforpeople/robobo-programming/wiki/images/bluetooth.png" alt="Bluetooth pairing">
</p>

---

### 3. Mount the Smartphone

Insert the smartphone gently into the Robobo base holder. Separate the holder arms with your fingers if necessary and slide the phone down until it is firmly seated in the dock.

---

### 4. Connect to Wi-Fi & Note the IP Address

1. Ensure the smartphone is connected to the same Wi-Fi network as the computer running ROS 2.
2. Launch the **Robobo** app on the smartphone.
3. On the startup screen, select your paired Robobo base from the dropdown.
4. Note the **Device IP address** shown on the screen (for example: `192.168.1.50`).

<p align="center">
  <img src="https://github.com/mintforpeople/robobo-programming/wiki/images/1573509399-Screenshot_20171027-104254.png" alt="Robobo App Base Selection and IP Address">
</p>

5. Tap **START** to start the Robobo service on the phone.

---

### 5. Launch ROS 2

On your ROS 2 workstation, start the `robobo_ros2` container node using the IP address from the previous step:

```bash
# Using ros2 launch
ros2 launch robobo_ros2 robobo.launch.py ip:=192.168.1.50 robot_name:=0

# Or using ros2 run
ros2 run robobo_ros2 robobo_container --ros-args -p ip:=192.168.1.50 -p robot_name:=0
```

Once connected, all base and smartphone topics, services, and actions will be available under `/robobo/robot_0/...`.

---

## Simulation Alternative: Unity Robobo Simulator

If you do not have physical robot hardware or an Android phone available, you can use the [Unity Robobo Simulator (RoboboSim)](https://github.com/mintforpeople/robobo-programming/wiki/Unity), which simulates the base and all smartphone modules.

The virtual ROS 2 nodes connect to the simulator using the exact same `ip` parameter:
* **Host Machine (Local):** Use `127.0.0.1` or `localhost`:
  ```bash
  ros2 launch robobo_ros2 robobo.launch.py ip:=127.0.0.1 robot_name:=0 robot_id:=0
  ```
* **Docker Container:** When using the pre-configured [Docker Environment](https://github.com/mintforpeople/robobo-programming/wiki/Using-Robobo-ROS2#docker-environment-pc-robobo), use `host.docker.internal` to reach the simulator running on your host machine:
  ```bash
  ros2 launch robobo_ros2 robobo.launch.py ip:=host.docker.internal robot_name:=0 robot_id:=0
  ```

---

## Troubleshooting

* **Connection Refused / Timeout:**
  - Verify that both devices are on the same Wi-Fi subnet.
  - Test connectivity from your computer terminal:
    ```bash
    ping 192.168.1.50
    ```
  - Ensure that your Wi-Fi router does not have **AP Isolation / Client Isolation** enabled, which prevents devices on the same Wi-Fi from talking to each other.
  - Check that your computer's firewall is not blocking incoming/outgoing connections.

* **Base Not Responding:**
  - Verify that the base is powered on and paired via Bluetooth.
  - Restart the Robobo app on the smartphone and press **START** again.

* **Camera Stream Not Starting:**
  - Verify that `robobopy_videostream` is installed in your Python environment:
    ```bash
    pip install robobopy_videostream
    ```
  - Call the camera start service:
    ```bash
    ros2 service call /robobo/robot_0/smartphone/camera/start_camera robobo_ros2_interfaces/srv/StartCamera "{}"
    ```
