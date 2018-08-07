Two aspects of a camera system needs to be calibrated:

* The camera distortion. 
* Perspective transformation.

### Calibrating camera distortion
A calibration is necessary to eliminate the effect of barrel or fisheye distortion. Refer to OpenCV's page [here](https://docs.opencv.org/3.1.0/dc/dbb/tutorial_py_calibration.html). We have an easy to use utility in `src/` folder called `calibration.py`. You need to put your pictures of the chessboard patten in `calibration` folder. Remember to delete the previous files in there. The utility would read all pictures from that folder and generate two pickle files for camera matrix and undistortion matrix. Read the final dozens of lines of `calibration.py` to understand how to use it. It is both a calibration utility and a library we use to undistort images in our main code.  