## For Odroid, Version 0.1
Function:

- (external) Power module
- (external) Arduino
- IMU
- Voltage divider for measuring battery voltage

There's some glare the the lower left section of the board. 

![PCB V0.1](https://c2.staticflickr.com/2/1772/42874411265_2b7ce1b685_b.jpg)

Issues:

- Bypass capacitors for MPU6050 are not properly placed, but the board works fine

## For Raspberry Pi 3B Version 0.2

I went more ambitious and designed one with onboard power and ESC. Also placed bypass capacitors closer to ICs.There are many test points on the board to poke probes in. Also, some modules can be disconnected from the rest and tested in a safe environment. 

Feature:
- Onboard 5V 2A Power module with Chipown AP4960A
- Onboard Arduino with pinouts for function extensions
- MPU6050
- Voltage divider for measuring battery voltage
- H bridge for driving a brushed 130 motor
- Many

![PCB board screenshot](https://c2.staticflickr.com/2/1819/43730249832_5eba80f482_b.jpg)

Issues:

- USB socket is badly placed and cannot be connected
- One Capacitor has wrong footprint, though it still works

![Photo of V0.2 PCB](https://c2.staticflickr.com/2/1771/29907842308_7934aa968d_b.jpg)

Since the USB doesn't work I programmed the Arduino through ICSP header. Then I realized there's no need for the expensive FTDI IC and USB socket. Also, without a boot loader programs occupy less memory and initialize much faster, which are good.

Here's this board on car
![PCB V2 on prototype car](https://c1.staticflickr.com/1/941/29907837948_ef3d0cc6aa_b.jpg)

## For Raspberry Pi 3B Version 0.3

Feature:

- Everything V2 has
- Removed FTDI chip and USB socket. Retained Arduino pinout for easy debugging.
- Added two capacitor to absorb voltage spikes resulted from H-bridge during off-time, when using lock phase control method
- Added a cute Buzz logo, if you have your hands on this board, check out its eye, it's a via!

![Detail view of Buzz's eye - a via!](https://c2.staticflickr.com/2/1772/28841770437_675333737d_b.jpg)

## (In progress) For Raspberry Pi CM3 

In progress, nothing to see here. You are welcomed to be involved.