
# RoboboSim

## Introduction

3D simulators that allow the use of realistic robot models such as CoppeliaSim or Gazebo are computationally cost software tools, complex to configure and not suitable for the starting educational level. But, on the other hand, if the simulators are too simple, the operation of sensors, motors and the physics of movement itself will be very different from those of the real robot. This means that students do not really learn robotics, since the problems they have to solve are different, so their training is clearly limited. 

<table>
  <tr>
    <td> <img src="https://github.com/mintforpeople/robobo-programming/wiki/images/world1_sim.jpg" width=500></td>
    <td><img src="https://github.com/mintforpeople/robobo-programming/wiki/images/city_robobosim.jpg" width=500></td>
   </tr> 
</table>

For these reasons, it was decided to develop our own simulator using Unity technology, which allows us to create a realistic and computationally light simulation, as well as allow the simulator to run in a browser. It should be noted here that Unity is used as a development engine for many video games, so it has usability and aesthetics similar to these, something that makes its acceptance by students greater. 

## Download

The simulator is fully functional although it is still in beta version, so some bugs could arise. The last version can be downloaded from the following links depending on your computer OS:

[MacOS](https://aiplus-app.theroboboproject.com/RoboboSimulator-4.4.7-Mac.zip): unzip the file and execute the app file. It could be necessary to launch it by pressing the CTRL button while double clicking on the file, only for the first time.

[Windows](https://aiplus-app.theroboboproject.com/RoboboSimulator-4.4.7-Win64.zip): unzip the file and execute the file "Robobo Simulator Win64.exe"

[Linux](https://aiplus-app.theroboboproject.com/RoboboSimulator-4.4.7-Linux.zip): unzip the file and execute the "Robobo Simulator Linux.x86_64" by double clicking or through a window terminal

## First steps

1 - [Download](#download) and install the last version of RoboboSim. 

2 - Launch RoboboSim on your computer. (*)

3 - Click on World Select. (*)

4 - Open “Four Walls” world. (*)

5 - Connect your program to the simulador: it varies depending on using the Scrath3 o Python library. The following sections explain how to connect to the simulator from both of them.

(*) Further information in the  [Robobo Inteface Section](#robobosim-interface).

### Connection from Scratch

Once you launched the simulator:

- Launch Chrome or Firefox and open our Scratch 3 interface: http://scratch.theroboboproject.com 
- Connect Scratch 3 and RoboboSim:
    - Robobo IP: Localhost
    - Click Connect

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/scratch_connection.png" width="400" 
</p>

If you need further information about the use of Robobo with Scracth you can check the [Scratch documentation](http://education.theroboboproject.com/en/scratch3).


### Connection from Python

To use it with [Python](https://github.com/mintforpeople/robobo-programming/wiki/python-doc), you just have to specify the IP address (localhost) in the class creation. as shown in this example:

```python

# This imports the library    
from robobopy.Robobo import Robobo

# This creates an instance of the Robobo class with the localhost IP address
rob = Robobo("localhost")

# This connects to the robobo base
rob.connect()

# This makes Robobo move straight during 4 seconds
rob.moveWheelsByTime(10,10,4)

# This disconnects from the robobo base
rob.disconnect()
```

If you need further information about the use of Robobo with Python you can check the [Python documentation](https://github.com/mintforpeople/robobo-programming/wiki/python-doc).

### Connection from ROS 2

To use RoboboSim with **ROS 2**, launch the `robobo_container` specifying the simulator address:
* When running ROS 2 locally on the host machine: `ip:=127.0.0.1` (or `localhost`).
* When running ROS 2 from inside Docker (such as with the [pc-robobo Docker environment](https://github.com/mintforpeople/robobo-programming/wiki/Using-Robobo-ROS2#docker-environment-pc-robobo)): `ip:=host.docker.internal`.

```bash
ros2 launch robobo_ros2 robobo.launch.py ip:=127.0.0.1 robot_name:=0 robot_id:=0
```

When connected to RoboboSim, the ROS 2 virtual node automatically exposes dedicated simulation topics and services under `/robobo/robot_<name>/sim/...`:
* **Topics:** `/sim/robot_location` & `/sim/location` (`RobotLocation`), `/sim/pose` (`Pose`).
* **Services:** `/sim/change_robot_location` (teleportation/reorientation), `/sim/reset_simulation` (scene reset).

For complete ROS 2 configuration and Docker instructions, see [Using Robobo with ROS 2](https://github.com/mintforpeople/robobo-programming/wiki/Using-Robobo-ROS2).

## RoboboSim Interface

Once you [launched the simulator](#first-steps), you will see the home screen:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/robobosim_ui_home_screen.png" width="700" 
</p>

The buttons in the home screen allow you to perform the following actions:

- **World select**: Allows to access to the selection of the different simulated worlds. If you click this button, you will access the following screen.

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/robobosim_ui_world_selection.png" width="700" 
</p>

- **Options**: Leads to the configuration and options menu. These options alter the behaviour of the simulator and allow you to adjust it to your needs:
  - **True Deterministic Mode**: Enforces 100% bit-for-bit reproducible runs and synchronized lockstep physics stepping. When enabled, random sensor noise is suppressed and the PhysX physics solver iterations are locked to fixed values, ensuring identical outcomes across runs regardless of hardware speed or frame rates. Ideal for automated testing, reinforcement learning, and reproducible scientific benchmarks.
  - **Simplified Physics**: Replaces complex physical wheel colliders and multi-body suspension calculations with lightweight planar kinematics. This significantly increases simulation speed and stability at accelerated time scales. **Note:** Simplified Physics operates independently from True Deterministic Mode—you can freely use either Simplified Physics or Realistic/Complex Physics with or without deterministic mode.
  - **Robot Type**: Selects the simulated robot model (Standard Robobo, AGV Robobo, etc.).
  - **Random Scene Behaviour**: Enables or disables procedural variations and object placement in supported simulation scenes.
  - **Flip Phone Camera / Gyro Sensor**: Reverses the camera orientation or gyroscope axes to match specific real-world device setups.
  - **Message Frequency & Voice**: Adjusts the telemetry status update rate and text-to-speech voice engine.

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/robobosim_ui_options.png" width="700" 
</p>

- **Help**: Displays the help on the wiki.

- **Exit**: Exits the simulator application and closes it. This behaviour is identical to using the close window button in the title bar of the program. 


### Inside a world

Once you access to the "Wold select" screen:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/robobosim_ui_world_selection.png" width="700" 
</p>

If you click on one of the world, for example "Four Walls", you will enter in that simulated world. You will see a screen like the following:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/robobosim_ui_four_walls.png" width="700" 
</p>

The icons on the top left side of the screen let you control the  behaviour of the simulation. Every button has a tooltip indicating its funtion.

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/robobosim_world_icons.png" width="400" 
</p>

Meaning of the icons, from left to right:

- **Back**: Ends the simulation and returns to the previous view.
- **Restart**: Restarts the simulation, returning the robot to the initial position indicated in the world by the blue arrow icon on the floor and the different interacting elements to their original state and positions. 
- **Pause/Play**: Pauses or resumes the simulation.
- **Centered/Free**: Toggles the control mode of the camera to be always located on the position of the robot in the world, following it when it moves, or to be fixed on the desired point, being able to move and rotate it with the mouse.
- **Speed**: Appears whenever Simplified Physics or True Deterministic Mode is active, allowing you to cycle simulation execution speed (e.g., 1x, 2x, 5x, 10x) without causing physics instability.
- **Robobo's Eye**: Activates and deactivates the robot's perspective interface, which allows us to see the phone's camera and Robobo's expression in real time, as well as interacting on Robobo's face with the mouse, simulating touches and gestures on the phone's screen.

## Advanced Usage: Headless & Batch Simulation

RoboboSim includes native support for headless, off-screen, and batch simulation runs. This mode is specifically designed for high-throughput, automated robotics workflows, such as:
- **Reinforcement Learning & Evolutionary Algorithms**: Training agents at maximum possible execution speeds without graphics bottlenecks.
- **Multi-Instance Parallel Execution**: Running dozens of simulated robots concurrently on a single machine or compute cluster.
- **Automated CI/CD & Regression Testing**: Verifying robot control algorithms deterministically in automated testing pipelines.
- **Scientific Benchmarks**: Ensuring bit-for-bit repeatability across experimental runs with True Deterministic Mode.

### Key Characteristics of Headless Mode

- **Max Speed by Default**: Headless mode runs by default **as fast as possible** (uncapped simulation speed), executing simulation steps tens or hundreds of times faster than real time depending on host CPU capacity.
- **Automatic True Deterministic Lockstep**: When launched in headless mode (`-batchmode` or `-headless`), the simulator defaults to True Deterministic Lockstep execution. In this mode, simulation physics advances in exact, discrete `FixedUpdate` ticks without frame drops, accumulator overshoot, or timing jitter caused by system load.
- **Decoupled Physics Engine**: Headless simulations can run with either high-speed **Simplified Physics** (default in batchmode) or full **Realistic Physics** (using `-realisticPhysics`), independently of deterministic stepping.
- **Off-Screen Camera Streaming**: When visual perception (such as ArUco marker tracking, color blob detection, or neural vision) is required in headless workflows, the onboard robot camera can be rendered off-screen via the GPU using `-cameraStream`. The simulator automatically culls all unnecessary scene overview cameras to preserve maximum frame rendering efficiency.

### Launching Headless Mode

To launch RoboboSim headlessly, pass `-batchmode -nographics` alongside the desired CLI flags:

**Windows:**
```cmd
"Robobo Simulator Win64.exe" -batchmode -nographics -headless -world CuatroParedes
```

**Linux:**
```bash
./Robobo\ Simulator\ Linux.x86_64 -batchmode -nographics -headless -world CuatroParedes
```

**macOS:**
```bash
./Robobo\ Simulator.app/Contents/MacOS/Robobo\ Simulator -batchmode -nographics -headless -world CuatroParedes
```

> **Note**: When using `-cameraStream` for video rendering, omit `-nographics` so the GPU graphics context remains active for off-screen rendering.

---

### Command-Line Arguments Reference

The following arguments can be passed to the simulator binary:

| Argument | Description | Default |
| :--- | :--- | :--- |
| `-headless` | Enables headless execution mode. Automatically enables lockstep determinism, uncapped max speed, and suppressed sensor noise. | `false` |
| `-batchmode` | Standard Unity flag to run without displaying a graphical window or accepting desktop window events. | N/A |
| `-nographics` | Standard Unity flag to initialize without a 3D graphics device. Omit if using `-cameraStream`. | N/A |
| `-world <name>` | Automatically loads the specified world upon startup (e.g. `CuatroParedes`, `CiudadFollow`, `Laberinto`, `Reciclaje`). | Loads menu |
| `-customWorld <path>` | Loads a custom world JSON file directly. | None |
| `-sceneConfig <json>` | Applies a dynamic JSON configuration to the scene (e.g., procedural spawn points, obstacles, ArUco targets). | None |
| `-sceneConfigFile <path>`| Loads the dynamic scene configuration from a JSON file on disk. | None |
| `-speed <multiplier>` | Sets the simulation speed multiplier. Accepts numerical multipliers (e.g. `1`, `5`, `10`) or `max` / `asFastAsPossible` / `uncapped` for maximum throughput. | `max` in headless, `1` in GUI |
| `-lockstep` | Forces synchronous lockstep mode (simulation ticks advance deterministically in response to client stepping or commands). | `true` in headless |
| `-freeRun` / `-noLockstep` | Disables lockstep in headless mode, allowing the simulation clock to free-run at the specified speed without pausing. | `false` |
| `-deterministic` | Enforces PhysX solver determinism (10 solver iterations, reuse collision callbacks, fixed delta time). | `true` in headless |
| `-fixedDeltaTime <sec>`| Sets the discrete physics timestep in seconds (e.g. `0.02` for 50Hz, `0.01` for 100Hz). | `0.02` (50Hz) |
| `-simplerPhysics` | Forces Simplified Physics (lightweight planar kinematics, ideal for maximum speed). | `true` in headless |
| `-realisticPhysics` | Forces Realistic Physics (wheel colliders, physical suspension, inertia tensors). | `false` in headless |
| `-noNoise` | Suppresses random noise in sensor readings (IR sensors, encoders, tilt). | `true` in deterministic |
| `-enableNoise` | Re-enables sensor noise in deterministic or headless mode. | `false` in deterministic |
| `-seed <int>` | Sets the seed for the pseudo-random number generator, guaranteeing identical procedural generation across runs. | `42` |
| `-port <int>` | Custom base port for standard Robobo communications (telemetry and commands). | `40404` |
| `-simPort <int>` | Custom port for simulator-specific control commands (location, resets, etc.). | `50505` |
| `-instance <id>` | Shorthand for multi-instance scaling. Automatically calculates ports using standard Robobo spacing: `BasePort = 40404 + (id-1)*10` and `SimBasePort = 50505 + (id-1)*10`, and writes logs to `logs/sim_instance_<id>.status`. | `0` |
| `-cameraStream` | Re-enables the robot onboard smartphone camera using off-screen GPU rendering while culling main scene cameras for efficiency. | `false` |
| `-quitAfter <seconds>` | Automatically closes the simulator after the specified number of simulated seconds have elapsed. | Disabled |
| `-statusFile <path>` | Writes simulation lifecycle status and heartbeats to the specified file for monitoring by supervisor scripts. | None |
| `-statusDir <dir>` | Writes instance status files to the specified directory as `sim_instance_<id>.status`. | None |

---

### Parallel Multi-Instance Execution

Because RoboboSim instances can run with custom network ports and zero graphical overhead, you can execute multiple instances simultaneously on a single workstation or server.

Each instance is given a unique `-instance <id>` index, which cleanly offsets network ports according to standard Robobo conventions so they match sequential `robot_id` indexing (`40404 + (id-1)*10` for robot, `40405 + (id-1)*10` for camera stream):
- Instance 1 (robot_id 0): Robot `40404`, Camera `40405`, Simulator `50505`
- Instance 2 (robot_id 1): Robot `40414`, Camera `40415`, Simulator `50515`
- Instance 3 (robot_id 2): Robot `40424`, Camera `40425`, Simulator `50525`
- ...

#### Python Multi-Instance Batch Example

The following Python script illustrates how to launch multiple headless instances in parallel, run a test simultaneously across all of them, and clean up the processes:

```python
import subprocess
import time
from robobopy.Robobo import Robobo
from robobosim.RoboboSim import RoboboSim

SIMULATOR_EXE = r"C:\Path\To\Robobo Simulator Win64.exe"
NUM_INSTANCES = 4
PROCESSES = []

try:
    # 1. Launch N headless simulator instances in parallel
    for i in range(1, NUM_INSTANCES + 1):
        cmd = [
            SIMULATOR_EXE,
            "-batchmode",
            "-nographics",
            "-headless",
            "-world", "CuatroParedes",
            "-instance", str(i),
            "-speed", "max"
        ]
        proc = subprocess.Popen(cmd)
        PROCESSES.append(proc)
        print(f"Launched RoboboSim Instance {i} (PID: {proc.pid})")

    # Give instances a brief moment to initialize network listeners
    time.sleep(3)

    # 2. Connect client libraries to each instance
    for i in range(1, NUM_INSTANCES + 1):
        robot_id = i - 1
        sim_port = 50505 + (robot_id * 10)

        # Connect standard robot API using standard robot_id (port 40404 + robot_id * 10)
        rob = Robobo("localhost", robot_id=robot_id)
        rob.connect()

        # Connect simulator management API
        sim = RoboboSim("localhost", port=sim_port)
        sim.connect()

        # Execute commands in parallel
        rob.moveWheels(50, 50)
        time.sleep(0.5)
        rob.stopMotors()

        location = sim.getRobotLocation(0)
        print(f"Instance {i} Robot Position: {location['position']}")

        sim.disconnect()
        rob.disconnect()

finally:
    # 3. Clean up simulator processes
    for proc in PROCESSES:
        proc.terminate()
        proc.wait()
    print("All simulator instances terminated.")
```

---

### Off-Screen Camera Streaming in Headless Batches

When training vision models or running algorithms that require camera input (e.g. OpenCV color blob tracking or ArUco detection), you can enable off-screen GPU camera rendering while keeping headless performance high:

```bash
"Robobo Simulator Win64.exe" -batchmode -headless -cameraStream -world CiudadFollow
```

**Key Advantages:**
- **Zero Display Window Overhead**: Operates without creating or updating a desktop window.
- **Main Camera Culling**: RoboboSim automatically disables the high-polygon main scene overview camera, rendering **only** the robot's onboard smartphone camera target texture.
- **Maximum Streaming Performance**: Delivers full video stream telemetry to ROS 2 or Python video websockets at high throughput.

---

## Tutorial with first steps
 
You can follow the steps in this pdf file to configure RoboboSim in Python, and start solving some basic challenges

[RoboboSim QuickStart](https://github.com/mintforpeople/robobo-programming/wiki/RoboboSim.pdf)

## RoboboSim library

The simulator provides a Python library named Robobosim.py that can be used to directly interact with the simulator. More information can be found in the [Robobosim.py library documentation](https://github.com/mintforpeople/robobo-programming/wiki/robobosimpy).

## Acknowledgement

<a href="https://aiplus.udc.es/">
  <img src="https://aiplus.udc.es/wp-content/uploads/2019/12/logo-naranja-100x100.png"
       alt="rosin_logo" height="80"align="left" >
</a>

Developing an artificial intelligence curriculum adapted to european high schools
<br>2019-1-ES01-KA201-065742<br>
More information: <a href="https://aiplus.udc.es/">aiplus.udc.es</a>

<br>

<img src="http://aiplus.udc.es/wp-content/uploads/2021/02/cofinanciadoEN.png"    alt="eu_flag" height="50" />
 <br>    
This project has been funded with support from the European Commission. This web reflects the views only of the author, and the Commission cannot be held responsible for any use which may be made of the information contained therein.
