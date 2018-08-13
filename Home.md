**Welcome** to the wiki page for VIP RC team.

## Who are we
We are a subteam of VIP team: "[Active Safety for Autonomous and Semi-Autonomous Vehicles](http://www.vip.gatech.edu/teams/active-safety-autonomous-and-semi-autonomous-vehicles)" led by Dr. Tsiotras.

The team was founded Fall 2017 with the goal of designing a super-compact autonomous vehicle with only onboard computing resources. 

## What's our goal
There are several criteria that may guide our work:

- The car can always be smaller. Can everything fit in a standard Miniz body? A bulky hummer body, or a low-profile sports car body? If yes, then can we fit everything in a smaller scale chassis? like a d-Nano sized chassis?
- The car can always benefit from more computing power. Can we put a Jetson on there? Or, if anything available, can we put something even more powerful?
- The car can usually benefit from more sensors. Can we put a optical flow sensor in there? Can we measure axle speed of each individual wheels? Can we measure suspension travel? A Lidar?

Usually the area to improve is quite clear and we don't need to look at this list. But it's good to have a goal you can get closer, but never there.

## Car info (Odroid based)

* 16.04 Ubuntu Mate w/ ROS Kinetic
* Username: odroid, Password: galanti5
* Using a student's GTWifi login
* IP address: https://autorc.herokuapp.com/
  * Whenever the odroid starts up and connects to the wifi, the IP address and timestamp is published to that website

## How are we doing it

We are currently constructing prototype cars and designing related software. The size of the car is approximately 1/28, around the size of an iPhone. 

Hardware wise, we are using a single board computer (Odroid XU4 / Raspberry Pi 3 / NVDIA Jetson TX2) for the heavy-lifting like vision, and an Arduino Nano for low level interfacing with ESC(electrical speed controller), Steering Servo, and various sensors (encoder, IMU, battery). We currently use standard hobby servos and ESCs (starting v0.2 PCB we have an onboard speed controller) for physically controlling the car. The car currently has a camera, an IMU, and a battery voltage sensor as input. Development for more sensors are under way. 

We've constructed several prototype cars. See [List of all previous and current car|List of all previous and current car] for more info.

## How we organize our work
Resources are scattered around three places: 
1. this github : codes
2. GrabCAD : design files for mechanical components and PCB
3. Google drive : Papers, presentations, and other resources not directly related to development

Ask a team member if you don't have access to all of them.

Since this wiki is under development, information may not be very organized. Look through the listed pages to see if any of them answers your question. If not, feel free to contact one of current team members.* Mayhul Arora
* Jun Chang
* Binit Shah
* Katie Sowders
* Sanjana Sridhar
* Michael Xie
* Nick Zhang
