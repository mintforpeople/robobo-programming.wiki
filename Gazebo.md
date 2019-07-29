# Gazebo usage example in Pyhton

We have included at https://github.com/mintforpeople/robobo-gazebo-simulator/tree/master/scripts,  a simple example program of the Robobo basic usage, written in Python. The file name is “robobo_validation.py”, and in it, the robot must move inside a squared arena without colliding with the walls for a predefined period. To do it, Robobo uses the infrared sensors and motors of the base (wheels, pan and tilt).

To run this example, first of all, the packages “robobo_gazebo” and “robobo_msgs” must be copied into the src folder of the workspace. Then, the program must be compiled with the Catkin tool.

In what follows, we will explain how this example can be executed using the Gazebo model and the real robot, to illustrate the main advantage of using ROS in robotics development, which allows to perform the initial steps in simulation and then easily transfer the result to the real robot:

## Usage in the Gazebo simulator
Launch the simulation on a new terminal, executing the following commands:

```bash
$ cd <workspace_name>
$ source devel/setup.bash
$ roslaunch robobo_gazebo robobo_validation.launch
```

As a result, the Robobo model will be loaded as shown in the following image:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/gazebo-1.jpg" width=700" 
</p>

Once the simulation is launched, open a new terminal to execute the Robobo program using the following commands:


```bash
$ cd <workspace_name>
$ source devel/setup.bash
$ cd src/robobo_gazebo/scripts
$ python robobo_validation.py
```

## Usage with the Robobo robot

Once the smartphone is linked to the robot base and connected to the same WI-FI network of the computer, open a new terminal and execute the following commands:

```bash
$ export ROS_MASTER_URI=http://IP:11311/
$ cd <workspace_name>
$ source devel/setup.bash
$ cd src/robobo_gazebo/scripts
$ python robobo_validation.py
```

In the first command, the IP must be replaced by the IP address shown in the top part of the Robobo Developer main screen, as shown in the following image:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/gazebo-2.png" width=300" 
</p>

The real robot should be placed in an arena similar to the one shown in Gazebo:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/gazebo-3.png" width=400" 
</p>

The threshold values used in the infrared sensors of the program, may need to be adjusted in the real operation to obtain a result equivalent to that of the simulated case.

***
<!-- 
    ROSIN acknowledgement from the ROSIN press kit
    @ https://github.com/rosin-project/press_kit
-->

<a href="http://rosin-project.eu">
  <img src="http://rosin-project.eu/wp-content/uploads/rosin_ack_logo_wide.png" 
       alt="rosin_logo" height="60" >
</a>

Supported by ROSIN - ROS-Industrial Quality-Assured Robot Software Components.  
More information: <a href="http://rosin-project.eu">rosin-project.eu</a>

<img src="http://rosin-project.eu/wp-content/uploads/rosin_eu_flag.jpg" 
     alt="eu_flag" height="45" align="left" >  

This project has received funding from the European Union’s Horizon 2020  
research and innovation programme under grant agreement no. 732287. 
