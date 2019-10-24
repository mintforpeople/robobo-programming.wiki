# The Robobo Developer app

The main element that makes a Robobo a robot compatible with ROS 2 in the iOS platform is the application Robobo Developer ROS2.

This application implements a proxy over the Robobo framework that makes it compatible with ROS 2. Robobo publishes all their sensors, in raw format, using a set of ROS 2 topics, one for each sensor. The detailed explanation of each topic can be found at [Documentation of Robobo ROS 2 Sensor Topics](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Sensors-ROS2). Regarding robot actuation, Robobo provides a set of ROS 2 service to command its movement and other actions. The detailed explanation can be found at [Documentation of Robobo ROS 2 Services](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Services-ROS2).


## Instalation

The installation of the Robobo Developer ROS2 application for iOS will be soon available from the Apple Store.

## Execution

In the iOS environment, the smartphone and the Robobo base must be paired by Bluetooth 4.0  Low Energy  in order to be able to communicate between them. If the desired Robobo base does not appear in the devices list, it may not be paired. Turn on the Robobo base without being connected to the battery charger and go to the bluetooth configuration screen of the phone, activate the discovery of nearby devices and, when it appears, select it to connect.

To run the application, select the Robobo robotic base and press the START button. After this all modules must be running, including the Robobo ROS 2 module which publishes the topics and starts all available services.

The developer must notice that ROS 2 platform does not longer use the concept of ROS MASTER, thus there is no need to set the environment variable ROS_MASTER_URI.

This ROS 2 version of the Robobo Developer application also includes a new user interface, that allows the ROS 2 developer to see some useful monitoring data in real-time (e.g. what the Robobo see in the camera, values of the accelerometer sensors or the error log). As the iOS version is still under development, this user interface could vary in future versions to standardize Android and iOS versions:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/ros2-ios-app-1.jpg" width="210" alt="Robobo Developer ROS 2 iOS Application screenshot">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/ros2-ios-app-2.jpg" width="210" alt="Robobo Developer ROS 2 iOS Application screenshot">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/ros2-ios-app-3.jpg" width="210" alt="Robobo Developer ROS 2 iOS Application screenshot">
</p>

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
