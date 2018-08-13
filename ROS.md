## Brief Summary of ROS

ROS is a widely used framework for robotics. The important part about ROS is that it's made up of separate nodes each responsible for their own operations. These nodes communicate with each other using topics. A node can subscribe to a topic and/or publish to a topic.

## Our nodes -- is this obsolete?

* **drive_node** - runs on the Arduino. Subscribes to throttle and steer_angle and converts the signal to PWM
* **image_processor** - takes images from image_raw and converts them to OpenCV images

## Our topics

* **/throttle** - Accepts values between -1 (reverse), 0 (stopped) and 1 (forward)

* **/steer_angle** - Accepts values between -1 (left), 0 (straight) and 1 (right)

* **/image_raw** - Raw images from camera 
