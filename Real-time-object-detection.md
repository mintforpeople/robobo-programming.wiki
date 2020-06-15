# Real-time object detection #

MINT has created a vision module to give the Robobo the ability to interpretate his  environment with the smartphone’‘s front camera. One of the methods uses in this module is real-time object detection. 
Object detection uses the frames captured by our smartphone's camera to detect the objects presents in the scene. To use this method it is necessary to first create an instance of the Robobo class and sending the IP of our smartphone and connect it. Then the `readDetectedObject()` method is called and it returns an object. The steps followed are shown below:

``` python
IP = "10.113.36.145"
rob = Robobo(IP)
rob.connect( )
obj = rob.readDetectedObject( )

```
The object returned by the method contains 6 values:
* The label of the detected object.
* The confidence level of the detected object (probability of success).
* The X coordinate of the center of the object in the image.
* The Y coordinate of the center of the object in the image.
* The width of the detection rectangle that contain the object.
* The height of the detection rectangle that contain the object

Each value can be accessed individually by typing the following:

``` python
label = obj.label
confidence = obj.confidence
x = obj.x
y = obj.y
height = obj.height
width = obj.width

```

The object detection method uses a network called "MobileNet V3", retrained to be used  in an educational robotics environment. This network can recognize the following tags:

**"Robobo, bowl, laptop, clock, scissors, fork, knife, spoon, cat, dog, remote control, keyboard, book, person, car, traffic light, stop sign, bottle, glass of wine, cup, banana, apple, orange, mouse, cell  phone, vase."**

#### Usage example

The following script shows an example that each time an object is detected, the Robobo will say out which is the object an the detection confidence percentage and it will display the same information on the  screen. 

``` python
def SayDetectObject( ):
    obj = rob.readDetectedObject( )
    text = f'{obj.label} detected at {round(obj.confidence*100)} percent'
    print(text)
    rob.sayText(text)

    for i in range(10):
        SayDetectObject( )

```
The following image (figure 1), show the script running. The robot has been placed in front of a bottle and the script has been run.


