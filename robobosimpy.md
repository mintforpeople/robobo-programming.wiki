# robobosim.py library

Robobosim.py is the library used to directly interact with the functions exclusive to the [simulator](https://github.com/mintforpeople/robobo-programming/wiki/Unity) for the Robobo educational robot (http://www.theroboboproject.com) in the Python language.

The robobosim.py library is designed to make it easier to work with the simulator, allowing, for example, to change the robot position directly, without moving the wheels (as if we were doing it by hand). It is important to keep in mind that no function in this library can be used in the real robot.

In this section, you can find basic documentation to install and start using this library.

## Installation

The library runs with **Python 3**, so it must be installed before using the library. 

Once you have installed Python 3, you can install the library with pip:

```
pip install robobosim
```


## Library methods description

### connect()
Establishes the connection to the simulator.

**Parameters**:
- robot_id (int): The ID of the robot. This parameter is incremental and starts at 0.


### getRobotLocation(robot_id)
Returns the location, in global coordinates, of the specified robot.

**Parameters**:
- robot_id (int): The ID of the robot. This parameter is incremental and starts at 0.


### setRobotLocation(robot_id, position=None, rotation=None)
Sets the location of the specified robot.

**Parameters**:
- robot_id (int): The ID of the robot. This parameter is incremental and starts at 0.
- position (dict): Dictionary with the coordinates (x, y, z) of the target position. If not specified, the current position is kept.
- rotation (dict): The ID of the robot. This parameter is incremental and starts at 0. If not specified, the current rotation is kept.

### resetSimulation()
Resets the state of the current simulation running on RoboboSim.

**Parameters**:
- This method does not receive any parameters.

## Sample code

To illustrate the use of these methods, the following example shows how  to read and modify Robobo's position in the simulator:

```python
# Import the library
from robobosim.RoboboSim import RoboboSim

# Connect to the RoboboSim
IP = "localhost"
sim = RoboboSim(IP)
sim.connect()

sim.wait(0.5)
# Get current location and print it
loc = sim.getRobotLocation(0)
print(loc["position"])
sim.wait(0.5)

# Move the Robot -20mm in the X axis
pos = loc['position']
pos["x"] -= 20
sim.setRobotLocation(0, loc['position'])
sim.wait(1)

# Reset the simulation
sim.resetSimulation()

sim.disconnect()
```

 