# Smart City Framework

Self-driving cars and smart city technologies seem to be a very promising field of application for intelligent robotics education in the future.The idea of using autonomous driving and smart cities as environments for robotics teaching is becoming quite popular. The creation of a full-scale model of a smart city and its subsequent implementation in different simulation software has been carried out.

The smart city used in this project is a scaled model of a city neighborhood represented, by a rectangular city layout of 3.5m x 4m. This layout is made up of an external two-way road, surrounding a central part that contains a roundabout, where four two-way road sections intersect. 
<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/city01.png" width=700 >
</p>

In order to carry out this model, here are two links:

* 1. **Plan** of the model lines: 
https://github.com/mintforpeople/robobo-programming/wiki/Plane.dwg

* 2. A zipped folder with the stl files to **3D print** the signs: 
https://github.com/mintforpeople/robobo-programming/wiki/3dmodels.7z

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/signs.png" width=700 >
</p>

## SmartCity, simulators options

When deciding on which simulator to work with, we recommend taking into account the level of knowledge and programming.ç

* If you want to use **Scratch 3.0**, you should use [RoboboSim](https://github.com/mintforpeople/robobo-programming/wiki/Unity).
* If your programming level is **Python**, you can decide between [CoppeliaSim](https://github.com/mintforpeople/robobo-coppelia-simulator) or [Gazebo](https://github.com/mintforpeople/robobo-programming/wiki/Gazebo).

## Associated libraries

The associated libraries, within Python, for recognising objects, lanes, etc. are the following:

* [Object recognition](https://mintforpeople.github.io/robobo.py/_modules/Robobo.html#Robobo.startObjectRecognition)
* [Lane detection](https://mintforpeople.github.io/robobo.py/robobo.html?highlight=lane%20detection#Robobo.Robobo.startLaneDetection)
* [Aruco](https://mintforpeople.github.io/robobo.py/robobo.html?highlight=aruco#Robobo.Robobo.readArucoTag)
* [Streaming](https://mintforpeople.github.io/robobo.py/robobo.html?highlight=stream#Robobo.Robobo.setStreamFps)