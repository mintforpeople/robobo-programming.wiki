# ROS 2 Programming

This user manual describes how to program the Robobo robot using ROS 2 (Robot Operating System version 2). This manual assumes some basic knowledge of the use of ROS and ROS 2 and its main concepts, and focuses exclusively on the particular description of how to use Robobo with ROS 2.
<!--
In order to use the Robobo educational robot from ROS 2, it is required to install and use the the 
<span style="color:red; font-weight:bold;"> AQUÍ ENLACE A GOOGLE PLAY</span> or the Robobo Developer ROS2 iOS app.

<a href="https://play.google.com/" target="_blank">Robobo Developer ROS2 Android app</a>
-->
<!--
Formato del enlace
[Robobo Developer ROS2 Android app] (https://play.google.com/store/apps/details?id=) 
-->

In summary this manual describes:
* How to install and configure the Robobo Developer ROS2 apps on an Android or iOS smartphones. These applications make the Robobo robot compatible with ROS 2.
* List and describe all the messages that can be exchanged between a ROS 2 program and the robot, in order to control its actuators and access its sensors.

As you will see in this manual, ROS 2 programs for the Robobo robot can not be run "inside" the robot, they must be run in a remote computer (or even a Raspberry Pi or any other small computer). Robobo exposes different ROS 2 nodes, so that developers can write ROS 2 programs as remote nodes that interact with Robobo.

The following sections provide all the detailed information required to use ROS with Robobo:
* [The Robobo Developer ROS 2 Android app](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Developer-ROS2-Android)
* [The Robobo Developer ROS 2 iOS app](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Developer-ROS2-iOS)
* [Using Robobo with ROS 2](https://github.com/mintforpeople/robobo-programming/wiki/Using-Robobo-ROS2)
* [Documentation of Robobo ROS 2 Services](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Services-ROS2)
* [Documentation of Robobo ROS 2 Sensor Topics](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Sensors-ROS2)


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

