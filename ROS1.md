# ROS1 Programming

This user manual describes how to program the Robobo robot using ROS (Robot Operating System). This manual assumes some basic knowledge of the use of ROS and its main concepts, and focuses exclusively on the particular description of how to use Robobo with ROS.

The following file contains a pdf tutorial with all the steps that must be performed in order to install, configure and run ROS in Robobo:

https://github.com/mintforpeople/robobo-programming/wiki/Robobo_ROS_tutorial.pdf

In order to use the Robobo educational robot from ROS (Robot Operating System), it is required to install and use the the [Robobo Developer](https://play.google.com/store/apps/details?id=com.mytechia.robobo.app.ros.robobodeveloper) Android app.  

In summary this manual describes:

* How to install and configure the Robobo Developer app on an Android smartphone. This application makes the Robobo robot compatible with ROS.

* List and describe all the messages that can be exchanged between a ROS program and the robot, in order to to control its actuators and access its sensors.

* Provide examples of how to write ROS programs in Python.

As you will see in this manual, ROS programs for the Robobo robot can not be run "inside" the robot, they must be run in a remote computer (or even a Raspberry Pi or any other small computer). Nevertheless, Robobo integrates a ROS master, so that developers can write ROS programs as remote nodes connected to the Robobo master (programmers can also use external masters if they want).


The following sections provide all the detailed information required to use ROS with Robobo:

* [The Robobo Developer Android app](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Developer)

* [Using Robobo with ROS](https://github.com/mintforpeople/robobo-programming/wiki/Using-Robobo-ROS)

* [Documentation of Robobo Services](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Services)

* [Documentation of Robobo Sensor Topics](https://github.com/mintforpeople/robobo-programming/wiki/Robobo-Topics)

***
<!-- 
    NEOTEC acknowledgement
-->

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/cdti.png" width=400" 
</p>

_Empresa subvencionada por el CDTI (Presupuestos Generales del Estado a cargo de la aplicación 27.12.467C.74908)
Concretamente, mediante el programa de Ayudas destinadas a nuevos proyectos empresariales de empresas innovadoras (Programa NEOTEC), al amparo de la Orden ECC/1333/2015, de 2 de julio._