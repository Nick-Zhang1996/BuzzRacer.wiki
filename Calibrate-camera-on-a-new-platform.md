Two aspects of a camera system needs to be calibrated:

* The camera distortion. 
* Perspective transformation.

## Calibrating camera distortion
A calibration is necessary to eliminate the effect of barrel or fisheye distortion. Refer to OpenCV's page [here](https://docs.opencv.org/3.1.0/dc/dbb/tutorial_py_calibration.html) for a good explanation. We have an easy to use utility in `src/` folder called `calibration.py`. You need to put your pictures of the chessboard patten in `calibration` folder. Remember to delete the previous files in there. The utility would read all pictures from that folder and generate two pickle files for camera matrix and undistortion matrix, which are saved in folder `calibrated`. Read the final dozens of lines of `calibration.py` to learn how to use it (or -h, I think that works too). It is both a calibration utility and a library we use to undistort images in our main code. Note that one calibration only works for camera+lens+resolution combination. If you change any of them you need to do everything all over again. Depending on the specific camera you use, you may or may not need to re-take calibration images after you change only resolution. Some cameras only use a subset of all available sensor area for some specific resolution setting. Also, picture mode may be different from video mode. Make sure you take those images in the exact same configuration as you would use in actual application.


## Generating perspective transformation matrix

For a discussion on code for perspective transformation see [here](https://docs.opencv.org/3.4.0/da/d6e/tutorial_py_geometric_transformations.html)

In a word, this process transform an image taken from onboard camera to one that is taken from a bird's eye perspective. In our application, given a point on camera output image, this algorithm provide us with the real-world coordinates of that point. So we can maneuver the car to that location(or do something else.)

Before we talk about how we organize this calibration process, let me introduce the real-world reference frame we use, commonly referred to as the car-frame(CF). This model assumes a flat ground and no suspension. The origin of CF is the center of rear axle's vertical projection on the ground. The XY plane is the ground plane. The X axis coincides with the real axle's projection on the ground, with the direction from origin to right side of the car as positive. The Y axis coincides with the vehicle centerline, with forward being the positive direction. I'm too lazy to draw a diagram, but I'm sure you can figure this out quite easily. Z axis points upward from the origin, needless to say, but we rarely use that except during mathematical derivation. If you're interested in the mathematical derivation, there're plenty of tutorials online. For our implementation, see `perspectiveCalibration.py`. 

### Detailed process
To calculate this transformation matrix, we need to correlate points in the camera frame to points in real world ref frame(CF). We again use our beloved chessboard pattern. Go to our GrabCAD repository and find 


