# Gazebo model tutorial

The Robobo model is compatible with Gazebo 7 (ROS Kinetic) or with Gazebo 9 (ROS Melodic). These two version can be dowloaded from:

* Gazebo 7: https://github.com/mintforpeople/robobo-gazebo-simulator

* Gazebo 9: https://github.com/mintforpeople/robobo-gazebo9-simulator

The readme file on the previous links contains written instructions of the model basic usage.

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/gazebo_main.png" width=600" 
</p>

As starting point, we encourage to watch the following video tutorial:

https://documentation.theroboboproject.com/gazebo/tutorial_gazebo.mp4

It contains a detailed explanation of the following aspects:
* Gazebo model installation
* Available ROS topics
* Available ROS services
* Running programs from Python scripts
* Example of application

## Real vs Simulated 

To run the same script in the real and simulated Robobo is very simple. 

### Real Robobo 

Starting with the real robot, to run a script, the following steps must be performed:

```bash
$ cd ~/<workspace_name>
$ source devel/setup.bash
$ export ROS_MASTER_URI=http://<<robobo_ip>>:11311/
```
Then, the script should be saved in the _robobo_examples/src_ folder

Next, the script must be made executable:

```bash
$ chmod +x <<name_script.py>>
```

Finally, this script must be executed:

```bash
$ rosrun robobo_examples <<name_script.py>>
```

### Simulated Robobo 

The first step is to configure simulation, as explained in https://github.com/mintforpeople/robobo-gazebo-simulator#simulation-configuration  

Then, the model must be launched using:

```bash
$ cd ~/<workspace_name>
$ source devel/setup.bash
$ roslaunch robobo_gazebo robobo.launch
```

Finally, the script must be executed as in the case of the real one:

```bash
$ rosrun robobo_examples <<name_script.py>>
```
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
