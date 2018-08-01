This page contains basic information on how to setup a Linux computer to develop and test code with the project. It is not intended to be a step by step tutorial, google each title for detailed walkthrough. You may need to adjust the order of the steps if necessary, if that is the case, come back after you succeeded and modify this page accordingly. 

### Prepare a distribution of Linux compatible with ROS
Ubuntu and Debian are officially supported, people have had success with Arch, Kali, etc. If you do not have a strong preference, I recommend Ubuntu. 
See here for more info [http://wiki.ros.org/kinetic/Installation](Link for all OSs)


### Install usual development tookchain
Git, gcc, build-essential, etc.  You'll probably pick them up when installing ROS and building OpenCV, so... Maybe just move on.

### Install Python, Numpy, Pandas, etc
Although ROS officially recommends Python 2.7, using Python 3.6 doesn't seem to pose any problem. I think I even used some 3.6 specific features in the code. Go with 3.6 

### Install OpenCV
I personally have had bad experience installing OpenCV with Conda, docker, or prebuilt packages. I recommend building form source. Don't forget `opencv_contrib` too. Our code is not very demanding on your computer, but you may build with CUDA if you want, especially if you plan to do AI stuff.

### (Optional) Build OpenCV with CUDA support
Justify your $500 graphics cards today! Sadly you're on your own with this, but the process isn't too complicated. (And I think there's a script in the repository for this) If you're working with NVDIA Jetson, I strongly strongly suggest you do it. Note however, just because your CV is built with CUDA doesn't mean your code is going to run faster.

[build cv with cuda support](https://www.pyimagesearch.com/2016/07/11/compiling-opencv-with-cuda-support/)
 

### Install ROS
We're using Kinetic.


[Ubuntu install of ROS Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)

[Link for all OSs](http://wiki.ros.org/kinetic/Installation)

### Install Catkin Tools
Some CMU grads tell me it's newer, better than `catkin_build`. I don't really see much difference. It does build different packages in isolation, and supposedly have some optimization. See [here](http://catkin-tools.readthedocs.io/en/latest/installing.html) for install guide. It's not too different from `catkin_build` in ROS official tutorial. 

### Clone our git repo
You don't seriously expect a tutorial for this, right?

We each have a branch. Don't make tons of branches, and don't push to others' branches without communicating with them.

### Verify that everything is correctly installed
Build the project with `catkin build rc_vip`  Does it work? It most likely will not because I've certainly missed something out. Google your error message and fix things accordingly. If there's something missing in this list, don't forget to come back and add it in here. Good Luck! 


### Some additional notes
The project is configured to generate firmware for Arduino. You may upload firmware to arduino within catkin tools by involking a script in the base folder of this repo `uploadToArduino.sh`. However, this method can cause problems to users not familiar with the process. If you wish to disable it, go to `CMakelist.txt` in BASE folder and comment out sections about Arduino firmware.

If you wish to use it. There are couple of things you need to keep in mind:

- This method cannot program through a programmer, at least I haven't tested it. If you're programming through ICSP header. I recommend 
    1. Make libraries with `rosrun rosserial_arduino make_libraries.py ./` in the Arduino library folder (you may not need to do this if you did not modify messages)
    2. Copy `firmware/arduino_main.cpp` to some location with `.ino` extension and open it with Arduino IDE
    3. Upload using programmer. If you don't know how to do this, Google.
- If you modify msg or srv files you need to generate libraries for rosserial_arduino first because there's a bug with catkin tools handling dependencies within a package correctly. Follow the instructions in `CMakelist.txt`, located around the section for Arduino.