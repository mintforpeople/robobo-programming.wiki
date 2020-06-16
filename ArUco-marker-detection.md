# ArUco marker detection in Python #

An ArUco marker is used as artificial beacon in robotics for location. The method implemented here is based on the [OpenCV implementation](https://docs.opencv.org/trunk/d5/dae/tutorial_aruco_detection.html)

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

The object detection method is based on the "MobileNet V3" ANN, retrained to adapt it to our educational robotics scope. This ANN can recognize the following tags:

**"Robobo, bowl, laptop, clock, scissors, fork, knife, spoon, cat, dog, remote control, keyboard, book, person, car, traffic light, stop sign, bottle, glass of wine, cup, banana, apple, orange, mouse, cell  phone, vase."**

#### Usage example

The following script shows an example where each time an object is detected, the Robobo will say by voice (speech production) the detected object and the detection confidence percentage, and it will display the same information on the  screen. 

``` python
def SayDetectObject( ):
    obj = rob.readDetectedObject( )
    text = f'{obj.label} detected at {round(obj.confidence*100)} percent'
    print(text)
    rob.sayText(text)

    for i in range(10):
        SayDetectObject( )

```
The following image shows the script output (bottom) when the robot detects a bottle that is placed in front of it as shown in the top part.

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/object-detection.jpg" width="500">
</p>
