Two aspects of a camera system needs to be calibrated:

* The camera distortion. 
* Perspective transformation.

### Calibrating camera distortion
A calibration is necessary to eliminate the effect of barrel or fisheye distortion. Refer to OpenCV's page [here](https://docs.opencv.org/3.1.0/dc/dbb/tutorial_py_calibration.html) for a good explanation. We have an easy to use utility in `src/` folder called `calibration.py`. You need to put your pictures of the chessboard patten in `calibration` folder. Remember to delete the previous files in there. The utility would read all pictures from that folder and generate two pickle files for camera matrix and undistortion matrix, which are saved in folder `calibrated`. Read the final dozens of lines of `calibration.py` to learn how to use it (or -h, I think that works too). It is both a calibration utility and a library we use to undistort images in our main code. Note that one calibration only works for camera+lens+resolution combination. If you change any of them you need to do everything all over again. Depending on the specific camera you use, you may or may not need to re-take calibration images after you change only resolution. Some cameras only use a subset of all available sensor area for some specific resolution setting. Also, picture mode may be different from video mode. Make sure you take those images in the exact same configuration as you would use in actual application.


### Generating the perspectiive transformation matrix
