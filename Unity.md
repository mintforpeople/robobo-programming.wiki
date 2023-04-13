
# RoboboSim

3D simulators that allow the use of realistic robot models such as CoppeliaSim or Gazebo are computationally cost software tools, complex to configure and not suitable for the starting educational level. But, on the other hand, if the simulators are too simple, the operation of sensors, motors and the physics of movement itself will be very different from those of the real robot. This means that students do not really learn robotics, since the problems they have to solve are different, so their training is clearly limited. 

<table>
  <tr>
    <td> <img src="https://github.com/mintforpeople/robobo-programming/wiki/images/world1_sim.jpg" width=500></td>
    <td><img src="https://github.com/mintforpeople/robobo-programming/wiki/images/city_robobosim.jpg" width=500></td>
   </tr> 
</table>

For these reasons, it was decided to develop our own simulator using Unity technology, which allows us to create a realistic and computationally light simulation, as well as allow the simulator to run in a browser. It should be noted here that Unity is used as a development engine for many video games, so it has usability and aesthetics similar to these, something that makes its acceptance by students greater. 

The simulator is fully functional although it is still in beta version, so some bugs could arise. The last version can be downloaded from the following links depending on your computer OS:

[MacOS](https://aiplus-app.theroboboproject.com/RoboboSimulator-2.9.12-CE-Mac.zip): unzip the file and execute the app file. It could be necessary to launch it by pressing the CTRL button while double clicking on the file, only for the first time.

[Windows](https://aiplus-app.theroboboproject.com/RoboboSimulator-2.9.12-CE-Win64.zip): unzip the file and execute the file "Robobo Simulator Win64.exe"

[Linux](https://aiplus-app.theroboboproject.com/RoboboSimulator-2.9.12-CE-Linux.zip): unzip the file and execute the "Robobo Simulator Linux.x86_64" by double clicking or through a window terminal

## Basic use

Once launched, the following window will appear:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/inicio_robobosim.jpg" width=500" 
</p>

By clicking on the *World Select* option, you enter this new window:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/world_robobosim.jpg" width=500" 
</p>

Where the available environments for simulation can be loaded. For instance, when clicking on the _Seesaw_ world, the following environment is shown:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/rampa_robobosim.jpg" width=500" 
</p>

As it can be observed, the Robobo model is loaded with some elements of this specific environment. By clicking over the Robobo, a new window will appear in the left bottom corner, which displays the first person view from the robot camera, together with the local IP address of the robot.

On the top left corner, three buttons are shown in blue. The left one stops the current simulation and deletes all the pending commands, the middle one pauses simulation, and the right one restarts simulation placing the robot back on the position established by the green arrow on the floor.

## Connection with Scratch and Python

To use this simulator with [Scratch3](http://education.theroboboproject.com/en/scratch3), start it and load one of the available worlds as explained above. Then go to: http://scratch.theroboboproject.com and in the IP address box, write *localhost* and press *connect*. The monitoring window will start showing the sensing values obtained from the simulator

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/scratch_robobosim.jpg" width=700" 
</p>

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

## Acknowledgement

<a href="https://aiplus.udc.es/">
  <img src="https://aiplus.udc.es/wp-content/uploads/2019/12/logo-naranja-100x100.png"
       alt="rosin_logo" height="80"align="left" >
</a>

Developing an artificial intelligence curriculum adapted to european high schools
<br>2019-1-ES01-KA201-065742<br>
More information: <a href="https://aiplus.udc.es/">aiplus.udc.es</a>

<br>

<img src="http://aiplus.udc.es/wp-content/uploads/2021/02/cofinanciadoEN.png"
     alt="eu_flag" height="50" />
 <br>    
This project has been funded with support from the European Commission. This web reflects the views only of the author, and the Commission cannot be held responsible for any use which may be made of the information contained therein.
