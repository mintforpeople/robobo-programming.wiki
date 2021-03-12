
# Robobo Unity Simulator

3D simulators that allow the use of realistic robot models such as CoppeliaSim or Gazebo are computationally cost software tools, complex to configure and not suitable for the starting educational level. But, on the other hand, if the simulators are too simple, the operation of sensors, motors and the physics of movement itself will be very different from those of the real robot. This means that students do not really learn robotics, since the problems they have to solve are different, so their training is clearly limited. 

<table>
  <tr>
    <td> <img src="https://github.com/mintforpeople/robobo-programming/wiki/images/unity1.png" width=400></td>
    <td><img src="https://github.com/mintforpeople/robobo-programming/wiki/images/unity2.png" width=420></td>
   </tr> 
</table>

For these reasons, it was decided to develop our own simulator using Unity technology, which allows us to create a realistic and computationally light simulation, as well as allowing the simulator to run in a browser. It should be noted here that Unity is used as a development engine for many video games, so it has a usability and aesthetics similar to these, something that makes its acceptance by students is greater. 

The simulator is fully functional although it is still in beta version, so some bugs could arise. The last version can be downloaded from the following links depending on your computer OS:

[MacOS](http://aiplus-app.theroboboproject.com/RoboboSimulator0.1.3Mac.app.zip): unzip the file and execute the following command from a terminal window in order to provide execution permission to this file: "chmod -R 777 RoboboSimulator0.1.3Mac.app"

[Windows](http://aiplus-app.theroboboproject.com/RoboboSimulator0.1.3-Win.zip): unzip the file and execute the file "Robobo Simulator C1.exe"

[Linux](http://aiplus-app.theroboboproject.com/RoboboSimulator0.1.3-Linux.zip): unzip the file and execute the following command from a terminal window in order to provide execution permission to this file: "sudo chmod +x Robobo Simulator C1 0.1.3.x86_64"

## Basic use

Once launched, the following window will appear:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/unity3.png" width=400" 
</p>

By clicking on the *World Select* option, you enter this new window:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/unity4.png" width=400" 
</p>

Where the available environments for simulation can be loaded. For instance, when clicking on the _Block_ world, the following environment is shown:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/unity5.png" width=400" 
</p>

As it can be observed, the Robobo model is loaded with some elements of this specific environment. By clicking over the Robobo, a new window will appear in the left bottom corner, which displays the first person view from the robot camera, together with the local IP address of the robot.

On the top left corner, three buttons are shown in blue. The left one stops the current simulation and deletes all the pending commands, the middle one pauses simulation, and the right one restarts simulation placing the robot back on the position established by the green arrow on the floor.

## Connection with Scratch and Python

To use this simulator with [Scratch3](http://education.theroboboproject.com/en/scratch3), start it and load one of the available worlds as explained above. Then go to: http://scratch.theroboboproject.com and in the IP address box, write *localhost* and press *connect*. The monitoring window will start showing the sensing values obtained from the simulator

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/unity6.png" width=800" 
</p>

To use it with [Python](https://github.com/mintforpeople/robobo-programming/wiki/python-doc), you just have to specify the IP address (localhost) in the class creation. as shown in this example:

```python

# This imports the library    
from Robobo import Robobo

# This creates an instance of the Robobo class with the localhost IP address
rob = Robobo("localhost")

# This connects to the robobo base
rob.connect()

# This makes Robobo move straight during 4 seconds
rob.moveWheelsByTime(10,10,4)

# This disconnects from the robobo base
rob.disconnect()
```

***
<!-- 
    NEOTEC acknowledgement
-->

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/cdti.png" width=400" 
</p>

_Empresa subvencionada por el CDTI (Presupuestos Generales del Estado a cargo de la aplicación 27.12.467C.74908)
Concretamente, mediante el programa de Ayudas destinadas a nuevos proyectos empresariales de empresas innovadoras (Programa NEOTEC), al amparo de la Orden ECC/1333/2015, de 2 de julio._