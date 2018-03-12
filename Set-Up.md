## Hardware 

Car Components
* Battery
* Odroid XU4
* Arduino Nano
* ESC 
* Steering Servo
* Stepper

Wiring
* Pin 3 connected to ESC
* Pin 5 connected to Servo
* Arduino connected to Odroid via Serial
* Wifi module connected to Odroid
* Battery connected to ESC and stepper
* Stepper connected to Odroid
* Power from Arduino connected to Servo
* Camera connected to Odroid via USB

## Software 

To start everything up run the following commands in terminal:
1) `roscore`
2) `rosrun rosserial_python serial_node.py /dev/ttyUSB0`
2) Use `rqt` -> Plugins -> Topics -> Message Publisher to change values manually