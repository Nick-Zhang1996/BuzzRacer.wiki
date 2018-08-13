Follow the same procedure in [[Setup a new computer for development|Setup a new computer for development]].


### Notes for Raspberry Pi
If you are working with a Raspberry pi, ROS provides an image that has most things installed [here](https://downloads.ubiquityrobotics.com)

Alternatively, follow this link: [Installing ROS Kinetic on the Raspberry Pi](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi)

If you intend to use Picam (the board via CSI interface) Verify that you have `raspicam_node` installed. If you follow the instructions and use ubiquity robots's SD image, you should have it already.h

### For all  platforms
To use a usb camera, you need to install `uvc_camera` 

Otherwise follow instructions specific to your camera/platform combination

### What next
Refer to [[Build rc_vip Project | Build rc_vip Project]] for building the project and run code
