# ArUco marker detection in Python #

An ArUco marker is used as artificial beacon in robotics for location. The method implemented here is based on the [OpenCV implementation](https://docs.opencv.org/trunk/d5/dae/tutorial_aruco_detection.html)

To work properly, first of all, Robobo users must perform a calibration process, as explained here:

[Aruco calibration app](https://github.com/mintforpeople/robobo-programming/wiki/Aruco-calibration-app)

ArUco detection uses the frames captured by the smartphone's camera to detect the markers presents in the scene. To use this method it is necessary to first create an instance of the Robobo class, send the IP of our smartphone, and connect it. Then, the `readTag()` method is called and it returns an object containing all the information.
``` python
readTag( )

Returns the last ArUco Tag detected by the robot.

Returns
	A Tag object

Return type Tag
```
The steps followed are shown below:

``` python
import sys, os
sys.path.append(os.path.join(os.path.dirname('_file_'), '.', 'robobo.py'))
from Robobo import Robobo

IP = "192.168.8.116"
rob = Robobo(IP)
rob.connect()

rob.wait(0.1)

# Adjusting the size of the marker
# In the case of the example, the marker has a size of 50 mm on each side.
rob.changeTagSize(50)

# Read and print Aruco
aruco = rob.readTag()
print(aruco)
```

The following message is displayed when the reading is done. 

``` python
Aruco, Id:3 cor1:{'x': 274, 'y': 355} cor2:{'x': 205, 'y': 356} cor3:{'x': 204, 'y': 423} cor4:{'x': 271, 'y': 422} tvecs:{'x': 0.01595161310201788, 'y': 90.26916097755098, 'z': 292.41035879251626} rvecs:{'x': -3.0443320209844424, 'y': 0.02413107153862281, 'z': 0.08075085940152558}
```

The object returned by the method contains 7 values:
* The ArUco ID.
* (x,y) coordinates of the four corners.
* Translation vector.
* Rotation vector.

The ID identifies the ArUco marker according to a binary drawing. 

The (x,y) coordinates of the four corners identify the position of the marker in the image, as shown in the following image:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/aruco1.jpg" width="500">
</p>

The translation vector gives us the distance between the ArUco and our robot. It has three terms (x, y, z). The first term provides the distance on the "x" axis between the ArUco and the Robobo. The second one returns the distance on the "y" axis, and the third one on the "z" axis. 

The rotation vector returns the angle on all three axes, between the ArUco and the Robobo. It also has three components (x, y, z). The first component returns the angle of rotation of the ArUco on the "x" axis, relative to our robot. The second, its rotation around the “y” axis, and the third, around the “z” axis. This method detects the ArUco in the scene if the four corners are inside the image.

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/aruco2.jpg" width="600">
</p>

Each value can be accessed individually by typing the following:

``` python
id= obj.id
cor1 = obj.cor1
cor2 = obj.cor2
cor3 = obj.cor3
cor4 = obj.cor4
tvec = obj.tvecs
rvec = obj.rvecs

```

‘cor1’, ’cor2, ‘cor3’ and ‘cor4’ correspond to the four corner coordinates of the ArUco marker in the image. ‘tvecs’ corresponds to the traslation vector, and ‘rvecs’ to the rotation vector. They are two Python dictionaries. To access to the individual terms in the dictionary, we must type the following:

``` python
x = obj.tvecs[“x”]
y = obj.tvecs[“y”]
z = obj.tvecs[“z”]

```


#### Usage example

The following script shows an example where we call the method `readTag()` and use the four corner coordinates to draw the edge of the marker. With the traslation vector (tvecs), we use the “z” term to show the distance between the ArUco and the Robobo:

``` python
import cv2
import numpy as np
import Robobo
import RoboboVideo

def drawAruco(id, cor1, cor2, cor3, cor4):
  
  try:
    pts = np.array(((cor1[‘x’], cord1[‘y’], (cor2[‘x’], cord2[‘y’]), (co3[‘x’], cord3[‘y’]),cor4[‘x’],cord4[‘y’])))
    cv2.polylines(test, [pts], True, (0,255,0), thickness = 2)
    x, y = int (cord1[‘x’]), int (cord1[‘y’])	
    cv2.putText(test, str(id), (x, y+20), 1, 1, color = (0,0,255), thickness =1)
  except IndexError:
    pass

  return test

IP = '192.168.0.17'
rob = Robobo(IP)
rob.connect()
video = RoboboVideo(IP)
video.connect()
rob.setLaneColorInversion(False)

while True:
  
  frame = video.getImage()
  #obtain the coefficients to the left and right lane and the reverse transformation matrix
  obj = rob.readTag()
  img = drawAruco(obj.id, obj.cor1, obj.cor2, obj.cor3, obj.cor4)
  value = obj.tvecs[‘z’]/10
  print(f’Distance: {value}\n’)
 
  cv2.imshow(‘smartphone camera’, img)
  if cv2.waitKey(1) & oxFF == ord(‘q’):
    video.disconnect()
    cv2.destroyAllwindows()
    break


```
The following image shows the script output (bottom) when the robot detects a Aruco tag that is placed in front of it as shown in the top part.

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/aruco_script.jpg" width="600">
</p>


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
