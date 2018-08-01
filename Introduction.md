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

![Kyosho Mini-z Overland Chassis](https://c1.staticflickr.com/1/861/41974237300_08c111a873_b.jpg)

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

![First Prototype of VIP-RC team](https://c2.staticflickr.com/2/1814/41974238110_a2fd4d240a_b.jpg)

#### 2nd Car (In Progress)
Addressing the drawbacks of the 1st prototype. We want something with lower CG, no propriatory electronics, and less useless bulky parts (centerpiece on Miniz Overland was designed around battery holder and Kyosho electronics, none of which we use). We bought two Atomic AMZ 4WD chassis. Development for this car has not finish yet.

![Atomic AMZ bare chassis](http://www.rcatomic.com/atomic/images/atomic/AMZ-KIT_l2.jpg)

#### Nick's TB04
This isn't really an official one. I put Same electronics on a Tamiya TB04 pro to help test code. Some software development was done with this car. If you see wheelbase / trackwidth that doesn't match our car's normal dimension, it's probably referring to this car. It's a 1/10.

Chassis:

- Tamiya TB04 Pro

Electronics:

- Odroid XU4
- PCB V0.1 (includes power module, Arduino Nano, and an MPU6050)
- Hobby Servo and ESC

![TB04 Test Car](https://c1.staticflickr.com/1/928/28841812107_27bd927404_b.jpg)

#### Car V1
In Summer 2018 I started designing a car from ground up with the belief that by making everything ourselves we can fully customize the car to our specific need. There are several lessons learned from previous cars:

- USB cameras are too large to fit inside any car body. USB connectors are also too large. 
- Using multiple breakout boards as modules make the car look messy
- Odroid is too large to fit in any body
- The list is shorter than I expected

![An early sketch of the car](https://c1.staticflickr.com/1/931/43730237772_8ffaaec327_b.jpg)

We have four SOB platforms that are candidates for this project: RPi 3B, RPi CM3, Odroid XU4, and NVDIA Jetson TX2.

Odroid has been our choice and serves us well. It's a good balance between power, peripheral, and size. However, I'm not using Odroid for this project because:

- Odroid is a bit too large to fit in car bodies. And there's no way we can shrink its size
- Odroid only takes USB cameras, which are large themselves and the connectors are themselves an issue

These eliminate the possibility of integrating Odroid into an elegant, compact solution. I am very interested in Jetson but I don't yet have the ability to design a carrier board for it (which is quite complicated but nevertheless doable, Connect Tech Inc. has various boards available, Ask Jun). Though I firmly believe we'll eventually switch to Jetson.

This leaves us with two RPis, which are essentially the same thing. I started with the standard 3B because it doesn't require any peripherals for itself (other than power). And since it's only my second PCB I want to keep things simple.  It turns out marginally larger than the car body (I picked out a 102mm wheelbase Mini Cooper body which is quite spacious), but with the groundwork laid out with 3B we can easily make another one around CM3. (CM3 is an RPi without all connectors, google it). And it should fit right in. 

So, I designed a PCB (V0.2 and later V0.3) to stack onto RPi. The PCB does not add to the space taken by RPi. It contains the following components:

- An onboard Arduino Nano (in V0.3 I removed the USB connector and FTDI chip)
- An output jack for Servo
- An H-bridge for driving the motor, I used SI4562 MOSFET just as original Mini-z racers
- A simple voltage divider for sensing battery voltage
- A 5v 2A power module for RPi and the board itself

![V0.2 PCB front](https://c2.staticflickr.com/2/1771/29907842308_7934aa968d_b.jpg)

You can find all schematics and board files in our Grabcad repo. 

If you are working with the board it is EXTREMELY IMPORTANT that your program does not short the V_batt rail with ground. If you do so the board would be instantly destroyed. And you'll be responsible to replace broken components on the board, which is likely a $0.20 misfit, so I guess it's not that big a deal. Remember to write all pins to LOW before you configure them to a different state. If you don't know what I'm talking about, ask me before you burn your program to the board.


I also did some updates to the code for the board, mostly optimization.

For more info, read PCB page.

I designed the chassis loosely to be compatible with Kyosho Miniz MR03. Here're some pictures

![Current CAD for Car V1](https://c1.staticflickr.com/1/928/41969571810_60a01d3b09_b.jpg)

![Front view of the car](https://c2.staticflickr.com/2/1776/42874402765_7e0d77e988_b.jpg)
Issues with this car:

- Camera FOV is not enough for tight turns, which is also a problem for our other cars. we may have the camera pan with front wheels or get two cameras. Or explore using two cameras (there are CSI extension boards for RPi)
- TBD

I think it would be a good direction to keep working on this platform. Focus on shrinking the size by switching to CM3 and solve the FOV problem. 


### How we organize our work
Resources are scattered around three places: 
1. this github : codes
2. GrabCAD : design files for mechanical components and PCB
3. Google drive : Papers, presentations, and other resources not directly related to development

Ask a team member if you don't have access to all of them.

Since this wiki is under development, information may not be very organized. Look through the listed pages to see if any of them answers your question. If not, feel free to contact one of current team members.