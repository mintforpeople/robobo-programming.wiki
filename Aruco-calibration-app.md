# ArUco calibration app #

Before proceeding to carry out any detection with Aruco method in Robobo, it is necessary to calibrate the camera. To do it, we have created a specific Android app that must be installed in the Robobo smartphone:

LINK TO THE APP

For calibration we need to print a ChArUco, a chessboard combined with ArUcos that tries to combine the benefits of both:

IMAGEN CHARUCO

The app calibrates the camera from a picture of the ChArUco, and it generates a file containing all calibration parameters, called _camera.properties_ inside the _properties_ folder, at the root of our smartphone. 

The App requires to specify the measurements of our ChArUco board (rows, columns, square size and marker size). Afterwards, you must take several photos to the ChArUco by pressing the "CAPTURE" button, and then press the "CALIBRATE" button. 

For calibration, we recommend to use a 8x11 CharUco, that can be obtained from the following website:  [calib.io](https://calib.io/pages/camera-calibration-pattern-generator )

ArUco detection uses the frames captured by the smartphone's camera to detect the markers presents in the scene. To use this method it is necessary to first create an instance of the Robobo class, send the IP of our smartphone, and connect it. Then, the `readTag()` method is called and it returns an object containing all the information. The steps followed are shown below:

``` python
IP = "10.113.36.145"
rob = Robobo(IP)
rob.connect( )
obj = rob.readTag( )

```
The object returned by the method contains 7 values:
* The ArUco ID.
* (x,y) coordinates of the first corner.
* (x,y) coordinates of the second corner.
* (x,y) coordinates of the third corner.
* (x,y) coordinates of the fourth corner.
* Translation vector.
* Rotation vector.

The ID identifies the ArUco marker according to a binary drawing. 

The (x,y) coordinates of the four corners identify the position of the marker in the image. 

The translation vector gives us the distance between the ArUco and our robot. It has three terms (x, y, z). The first term provides the distance on the "x" axis between the ArUco and the Robobo. The second one returns the distance on the "y" axis, and the third one on the "z" axis. 

The rotation vector returns the angle on all three axes, between the ArUco and the Robobo. It also has three components (x, y, z). The first component returns the angle of rotation of the ArUco on the "x" axis, relative to our robot. The second, its rotation around the “y” axis, and the third, around the “z” axis. This method detects the ArUco in the scene if the four corners are inside the image. 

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
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/object-detection.jpg" width="500">
</p>
