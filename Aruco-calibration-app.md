# ArUco calibration app #

Before proceeding to carry out any detection with Aruco method in Robobo, it is necessary to calibrate the camera. To do it, we have created a specific Android app that must be installed in the Robobo smartphone:

<a href="https://github.com/mintforpeople/robobo-programming/wiki/calibration-app.zip">download the app</a>

For calibration we need to print a ChArUco, a chessboard combined with ArUcos that tries to combine the benefits of both:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/charuco.jpg" width="600">
</p>

The app calibrates the camera from a picture of the ChArUco, and it generates a file containing all calibration parameters, called _camera.properties_ inside the _properties_ folder, at the root of our smartphone. 

The App requires to specify the measurements of our ChArUco board (rows, columns, square size and marker size). Afterwards, you must take several photos to the ChArUco by pressing the "CAPTURE" button, and then press the "CALIBRATE" button:

<p align="center">
<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/calibracion_app.jpg" width="400">
</p>


For calibration, we recommend to use a 8x11 CharUco, that can be obtained from the following website:  [calib.io](https://calib.io/pages/camera-calibration-pattern-generator). The default Aruco tags are from the 4x4_1000 dictionary, with 100mm sides

Detailed information regarding the Charuco calibration process can be found here:

[Charuco calibration app](https://github.com/mintforpeople/robobo-hri-vision/blob/module_tensorflow/app/src/main/java/com/mytechia/robobo/framework/vision/TagCalibrationApp.md)