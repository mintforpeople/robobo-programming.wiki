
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

[MacOS](https://aiplus-app.theroboboproject.com/RoboboSimulator-4.4.1-Mac.zip): unzip the file and execute the app file. It could be necessary to launch it by pressing the CTRL button while double clicking on the file, only for the first time.

[Windows](https://aiplus-app.theroboboproject.com/RoboboSimulator-4.4.1-Win64.zip): unzip the file and execute the file "Robobo Simulator Win64.exe"

[Linux](https://aiplus-app.theroboboproject.com/RoboboSimulator-4.4.1-Linux.zip): unzip the file and execute the "Robobo Simulator Linux.x86_64" by double clicking or through a window terminal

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

- **Options**: Leads to the configuration and options menu. These options alter the behaviour of the simulator and allow you to adjust it to your needs.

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
- **Restart**: restarts the simulation, returning the robot to the initial position indicated in the world by the blue arrow icon on the floor and the different interacting elements to their original state and positions. 
- **Pause/Play**: Pauses or resumes the simulation.
- **Centered/Free**: Toggles the control mode of the camera to be always located on the position of the robot in the world, following it when it moves, or to be fixed on the desired point, being able to move and rotate it with the mouse.
- **Robobo's Eye**: Activates and deactivates the robot's perspective interface, which allows us to see the phone's camera and Robobo's expression in real time, as well as interacting on Robobo's face with the mouse, simulating touches and gestures on the phone's screen.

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
