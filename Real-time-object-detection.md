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

#### Current implementation

*OpenCv basic camera module*

This module is implemented using the OpenCV library.
To use this module on your Robobo project you must declare it on the `modules.properties` file of the project as follows:
 ``` java
 robobo.module.XX = com.mytechia.robobo.framework.hri.vision.basicCamera.opencv.OpenCVCameraModule
```

## Face detection module:

This module provides the functionality of detecting faces on captured images.

The interface of the module only contains methods to manage the subscription of the listeners:

``` java
public interface IFaceDetectionModule extends IModule{

  public void suscribe(IFaceListener listener);

  public void unsuscribe(IFaceListener listener);
}
```

The listener interface is the following:

``` java
public interface IFaceListener {

  void onFaceDetected(PointF faceCoords, float eyesDistance);

  void onFaceAppear(PointF faceCoords, float eyesDistance);

  void onFaceDissapear();
}
```

`onFaceDetected()` returns the coordinates of the detected face and the distance between eyes, measured in pixels, `onFaceAppear()` is called when a face is detected for
the first time and `onFaceDissapear()` when a face is lost for five frames.

>Note: Only one face detection per image is supported at this moment

This module depends on the `basicCameraModule`
#### Obtaining the instance of the module

``` java
IFaceDetectionModule faceModule = roboboManager.getModuleInstance(IFaceDetectionModule.class);
```

#### Current implementation ####

*Android face detection module:*

This implementation was developed using the `FaceDetector` class provided by the Android API.

To use this module on your ROBOBO project you must declare it on the `modules.properties` file of the project.

``` java
robobo.module.0 = com.mytechia.robobo.framework.hri.vision.faceDetection.android.AndroidFaceDetectionModule
```

## Color measurement module: ##

This module allows to detect the main color of the scene, spliting it in the three
RGB channels.

The interface of the module only allows the developer to suscribe and unsuscribe to the
feed of color notifications.
If we want to receive those notifications, the interface 'IColorMesauredListener' must
be implemented.

```java
public interface IColorMesauredListener {

    void onColorMesaured(int r, int g, int b);
}
```

`onColorMesaured()` returns the main color of the scene splitted in the three
RGB channels.
#### Obtaining the instance of the module ####

``` java
IColorMeasurementModule colorMeasurementModule = roboboManager.getModuleInstance(IColorMeasurementModule.class);
```

#### Current implementation ####


*OpenCvColorMeasurementModule*:

  To use this module on your ROBOBO project you must declare it on the `modules.properties` file of the project.

  ```
  robobo.module.0 = com.mytechia.robobo.framework.hri.vision.colorMesaurement.opencv.OpenCVColorMesaurementModule
  ```



## Blob tracking module: ##

This module allows to track color blobs the scene, spliting it in the three
RGB channels.

```java
public interface IBlobTrackingModule extends IModule{
    void configureDetection(boolean detectRed, boolean detectGreen, boolean detectBlue, boolean detectCustom);
    void suscribe(IBlobListener listener);
    void unsuscribe(IBlobListener listener);
    void setThreshold(int th);


}
```

The interface of the module only allows the developer to suscribe and unsuscribe to the feed of color blob notifications ad configurate the behavior of the module.
If we want to receive those notifications, the interface 'IBlobListener' must
be implemented.

```java
public interface IBlobListener {
    void onTrackingBlob(Blob blob);
    void onBlobDisappear(Blobcolor c);

}
```

`onTrackingBlob()` returns a `Blob` object, with the information of the currently tracked blob. `onBlobDisappear()` is used to notify the user when a tracked blob is lost.

#### Obtaining the instance of the module ####

``` java
IBlobTrackinModule blobTrackingModule = roboboManager.getModuleInstance(IBlobTrackingModule.class);
```
#### Current implementation ####

*OpenCvBlobTrackingModule:*

  To use this module on your ROBOBO project you must declare it on the `modules.properties` file of the project.
  ```java
  robobo.module.0 = com.mytechia.robobo.framework.hri.vision.blobTracking.opencv.OpenCVBlobTrackingModule
  ```

The javadoc documentation of this module can be found [here](http://documentation.theroboboproject.com/native-development/vision/javadoc/)
