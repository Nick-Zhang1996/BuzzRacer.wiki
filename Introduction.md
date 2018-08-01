**Welcome** to the wiki page for VIP RC team.

### Who are we
We are a subteam of VIP team: "[Active Safety for Autonomous and Semi-Autonomous Vehicles](http://www.vip.gatech.edu/teams/active-safety-autonomous-and-semi-autonomous-vehicles)" led by Dr. Tsiotras.

The team was founded Fall 2017 with the goal of designing a super-compact autonomous vehicle with only onboard computing resources. 

### What's our goal
There are several criteria that may guide our work:

- The car can always be smaller. Can everything fit in a standard Miniz body? A bulky hummer body, or a low-profile sports car body? If yes, then can we fit everything in a smaller scale chassis? like a d-Nano sized chassis?
- The car can always benefit from more computing power. Can we put a Jetson on there? Or, if anything available, can we put something even more powerful?
- The car can usually benefit from more sensors. Can we put a optical flow sensor in there? Can we measure axle speed of each individual wheels? Can we measure suspension travel? A Lidar?

Usually the area to improve is quite clear and we don't need to look at this list. But it's good to have a goal you can get closer, but never there.


### How are we doing it

We are currently constructing prototype cars and designing related software. The size of the car is approximately 1/28, around the size of an iPhone. 

Hardware wise, we are using a single board computer (Odroid XU4 / Raspberry Pi 3 / NVDIA Jetson TX2) for the heavy-lifting like vision, and an Arduino Nano for low level interfacing with ESC(electrical speed controller), Steering Servo, and various sensors (encoder, IMU, battery). We currently use standard hobby servos and ESCs (starting v0.2 PCB we have an onboard speed controller) for physically controlling the car. The car currently has a camera, an IMU, and a battery voltage sensor as input. Development for more sensors are under way. 

We've constructed several prototype cars, and they'll be briefly discussed here

#### First prototype
Chassis: 

- Kyosho Mini-z Overland


Electronics:

- Odroid XU4
- Servo controller board is replaced with one retrieved from a 9g hobby servo
- ESC is aftermarket hobby ESC

Control Algorithm:

- Pure pursuit

Main Drawbacks:

- Messy, doesn't look like a ''finished'' product
- Suspension too soft, ended up disabling it

Here's our first successful lap with the 1st prototype car [video link](https://youtube.com/edit?o=U&video_id=9B2OcMMGKPY)

(add pic here)

#### 2nd Car (In Progress)
Addressing the drawbacks of the 1st prototype. We want something with lower CG, no propriatory electronics, and less useless bulky parts (centerpiece on Miniz Overland was designed around battery holder and Kyosho electronics, none of which we use). We bought two Atomic AMZ 4WD chassis. Development for this car has not finish yet.


#### Nick's TB04
This isn't really an official one. I put Same electronics on a Tamiya TB04 pro to help test code. Some software development was done with this car. If you see wheelbase / trackwidth that doesn't match our car's normal dimension, it's probably referring to this car. It's a 1/10.

Chassis:

- Tamiya TB04 Pro

Electronics:

- Odroid XU4
- PCB V0.1 (includes power module, Arduino Nano, and an MPU6050)
- Hobby Servo and ESC

(pic here)

#### Car V1
In Summer 2018 I started designing a car from ground up with the belief that by making everything ourselves we can fully customize the car to our specific need. There are several lessons learned from previous cars:

- 

### How we organize our work
Resources are scattered around three places: 
1. this github : codes
2. GrabCAD : design files for mechanical components and PCB
3. Google drive : Papers, presentations, and other resources not directly related to development

Ask a team member if you don't have access to all of them.

Since this wiki is under development, information may not be very organized. Look through the listed pages to see if any of them answers your question. If not, feel free to contact one of current team members.