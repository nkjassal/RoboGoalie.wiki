![](http://www.build18.org/images/build18logo.png)

# Welcome to the RoboGoalie Wiki

### Team Members

[Neil Jassal](http://build18.herokuapp.com/garage/profile/njassal/), [Don Zheng](http://build18.herokuapp.com/garage/profile/zhaodonz/), [Erin Hsi](http://build18.herokuapp.com/garage/profile/ehsi/), [Anna Bandecca](http://build18.herokuapp.com/garage/profile/abandecc/)

## A Robotic Air Hockey Opponent
### Project Description

This project is a game of air hockey with a human facing off against a robot player. The robot, mounted on top of the air hockey "table," will block and return a puck launched by the human player. Computer vision is utilized to compute the trajectory of the incoming puck in real-time, while a motor-operated paddle deflects the ball.

Our initial design came from the simple idea of having a robot blocking/hitting a ball back to a person. From this, the air hockey idea was elaborated upon and more research was conducted to get the specificities to put the idea into actuality. From our research, one other person has done a [similar project using a 3D printer for parts](http://jjrobots.com/air-hockey-robot-a-3d-printer-hack/).  We used this as a good reference on how to implement our own designs.

# Table of Contents
1. [Parts List](https://github.com/nkjassal/RoboGoalie/wiki#parts-list)
2. [Project Design](https://github.com/nkjassal/RoboGoalie/wiki#project-design)
  3. [Technical Design](https://github.com/nkjassal/RoboGoalie/wiki#technical-design)
    4. [Mechanics](https://github.com/nkjassal/RoboGoalie/wiki#mechanics-for-the-robot)
  5. [Code](https://github.com/nkjassal/RoboGoalie/wiki#code)
    6. [Computer Vision](https://github.com/nkjassal/RoboGoalie/wiki#computer-vision-cv)
    7. [Motor Control](https://github.com/nkjassal/RoboGoalie/wiki#motor-control-mc)
    8. [Safety](https://github.com/nkjassal/RoboGoalie/wiki#safety-control)
9. [Build Week 2016](https://github.com/nkjassal/RoboGoalie/wiki#build-week-2016-progress)
  10. [Day 0](https://github.com/nkjassal/RoboGoalie/wiki#day-0-sunday-january-10)
  11. [Day 1](https://github.com/nkjassal/RoboGoalie/wiki#day-1-monday-january-11)
  12. [Day 2](https://github.com/nkjassal/RoboGoalie/wiki#day-2-tuesday-january-12)
  13. [Day 3](https://github.com/nkjassal/RoboGoalie/wiki#day-3-wednesday-january-13)
  14. [Day 4](https://github.com/nkjassal/RoboGoalie/wiki#day-4-thursday-january-14)
  15. [Day 5](https://github.com/nkjassal/RoboGoalie/wiki#day-5-friday-january-15)
16. [Build 18 Info](https://github.com/nkjassal/RoboGoalie/wiki#build18-information)

### Parts List

| Part | Description | Quantity | Price per Unit ($) | Total Price ($) |
| :--: |:-----------:| :-------:| :----------------: | :-------------: |
| [USB 2.0 Extension Cable](http://amzn.to/1N2corw) | More wire to mount webcam | 1 | 5.00 | 5.00 |
| [Playstation Eye](http://amzn.to/1XFJjoC) | Detecting game components | 1 | 7.98 | 7.98 | 
| [Rpi Motor Controller](http://bit.ly/1zLrkWN) | For controlling the stepper motor | 1 | 22.50 | 22.50 |
| [Female 2.1mm to Screw Power Adapter](http://amzn.to/1lWzHKm) | For powering motor controller | 1 | 2.39 | 2.39 |
| [12V 5A switching power supply](http://bit.ly/1NOfQtp) | For powering motor controller | 1 | 24.95 | 24.95 |
| [Brass Standoffs for PI HATs](http://bit.ly/1NxTxWL) | Standoffs for motor controller | 2 | 0.75 | 1.50 |
| [Molex to Wire Adapter](http://amzn.to/1YQLojU) | For powering motor controller | 1 | 1.85 | 1.85 |
| [Pi Cobbler](http://bit.ly/1tnbdui) | For using GPIO pins on breadboard | 1 | 6.95 | 6.95 |
| [Alphanumeric Display](https://www.adafruit.com/products/1911) | For displaying score | 1 | 13.95 | 13.95 |
| [Metal Casters](http://bit.ly/1jGjmrv)| For making sure the puck moves | 3 | 1.99 | 5.97 |
| [Tabletop Turbo Soccer](http://amzn.to/1lWw734) | Air Hockey Puck | 1 | 5.99 | 5.99 |
| [Colored Masking Tape](http://amzn.to/1XKYimv) | To make things different color | 1 | 7.43 | 7.43 |
| [Push Solenoid](http://bit.ly/1NaZEwo) | For hitting the puck back | 1 | 14.95 | 14.95 |
| [Stepper Motor 4V 1.2A](http://bit.ly/1Qn73xg) | For moving the paddle | 1 | 19.95 |19.95 |
| [NEMA17 Fan](http://amzn.com/B00I50GAZG) | Keeping the motor cool | 1 | 1.95 | 1.95 |
| [T-Nut](http://amzn.com/B00T6J4Y5I) | Attaching to frame | 1 | 6.25 | 6.25 |
| [Sliding Bearing (carriage)](http://www.mcmaster.com/#6723k11/=1043ppv) | Moving paddle | 1 | 6.26 | 6.26 |
| [Guide Rail (500mm long, 27mm wide)](http://www.mcmaster.com/#6723k2/=1043rre) | Moving paddle | 1 | 30.00 | 30.00 |
| [Aluminum T-slot Frame 30x30 (2 ft)](http://www.mcmaster.com/#5537t97/=1043rlv) | Frame | 1 | 9.47 | 9.47 |
| [MXL Pulley 40 tooth](http://www.mcmaster.com/#1375k51/=1043s5l) | Linear actuator | 2 | 13.02 | 26.04 |
| [Sleeve Bearing](http://www.mcmaster.com/#6658k43/=1043swg) | Pulley | 1 | 5.81 | 5.81 |
| [Flanged Bearing (5mm)](http://www.mcmaster.com/#6659k66/=1044t4o) | Motor shaft | 1 | 1.82 | 1.82 |
| [Flanged Bearing (1/4 shaft)](http://www.mcmaster.com/#1677k1/=1044thj) | Idler shaft | 2 | 0.88 | 1.76 |
| [Aluminum Plate Stock](http://www.mcmaster.com/#89015k231/=104534e) | Connectors | 1 | 11.42 | 11.42 |
| [ABS (black, 1 ft long)](http://www.mcmaster.com/#8712k191/=10453gb) | Housings | 1 | 10.30 | 10.30 |
| [Sleeve Bearing](http://www.mcmaster.com/#6389k113/=10454bd) | Paddle Support | 2 | 0.64 | 1.28 |
| [Flanged Bearing (1/8 shaft)](http://www.mcmaster.com/#2827n1/=10454ot) | Solenoid Mount | 1 | 3.08 | 3.08 |
| [Flanged Bearing (1/4 shaft)](http://www.mcmaster.com/#2827n3/=10454yd) | Paddle Support | 2 | 3.32 | 6.64 |
| [Timing Belt](http://www.mcmaster.com/#1679k684/=1045arp) | Linear Actuator | 2 | 5.10 | 10.20 |
| [Camera Mount Bracket](http://www.mcmaster.com/#47065t216/=1045mxs) | Camera | 1 | 5.51 | 5.51 |
| [Stepper Motor 2.1V 1A](http://amzn.to/1PJSMMw) | For moving the paddle | 1 | 23.99 | 23.99 |

### Project Design
All code and SolidWorks Schematics are uploaded to GitHub: 
https://github.com/nkjassal/RoboGoalie

#### Technical Design

##### Mechanics for the Robot

The system consists of a linear slide rail with a sliding carriage attached to a timing belt. The timing belt runs around a pulley system (two individual pulleys) at either end of the rail. This is driven by a stepper motor, chosen for its ability to run in two directions quickly and accurately. As the motor runs, the driving pulley and the idler pulley both spin, pulling the carriage along with it, ultimately moving the robot side-to-side.

The paddle is powered by a push-pull solenoid. It is supported by two guide rails that slide in and out along with the solenoid as the paddle is pushed forward. The paddle itself hangs below the linear slide rail to allow space for the puck to pass under the whole robot, in case the player wins.

#### Code

##### Computer Vision (CV)

Here is the goal of our initial vision code. We want to be able to detect the different pucks, which are represented by different colored circles. The two blue circles represent the "goal" and the location of the frame for the robot. 

<span align="center">
  <img src="http://i.giphy.com/W7dbMS86cEVyw.gif">
  <img src="http://i.giphy.com/wxQCPVNUtfJpC.gif">
</span>

Based on the position of the incoming "pucks" our robot goalie predicts the trajectory of the pucks and reacts accordingly to block the puck from the goal.

##### Motor Control (MC)


##### Safety Control

Both the CV and MC codes have built in security controls to ensure the safety of the motor. Since the motor is such an important part in our project, and has the ability to easily burn out if it moves outside certain bounds, we had to create code that sends commands to the motor controller to shut off the motor when a situation deemed unsafe occurs.

In any case deemed unsafe for operation, the motor controller sends a command to cut the motor to cease movement momentarily, until the next command overrides the previous stop.  Mostly, the code centers around out of bound movements, such as if the robot moves within a certain distance from the edges of the rail or if the command to move is over a preset threshold. This makes sure that the robot does not hit the edges of the rail, go over this distance, or move too much that would overheat and ultimately burn out the motor.

***

## Build Week 2016 Progress
### Day 0: Sunday, January 10
<span align="right">
  <img src="http://i.imgur.com/58VMeJ6.jpg" width="350"/>
</span>

<img align="right" src="http://i.imgur.com/X7aO0tc.jpg" width="400">

* Received and inventoried all parts 
> * Found discrepancy between the Quad Alphanumeric Display that we ordered
> * Actually received Monochrome LCD Display instead

* Soldered terminal blocks and GPI headers onto Raspberry Pi Motor HAT

* Ensured all electronics were in working condition
> * Tested codes for camera and motor

* Continued CADing final designs for the frame and robot
<span align="right">
  <img src="http://i.imgur.com/kK6G4bt.png" width=610>
</span>

***

### Day 1: Monday, January 11
<img align="right" src="http://i.imgur.com/aTJZ0h3.jpg" width=300>
* Setup and continued testing motor codes on Raspberry Pi

* Worked on configuring camera code to run on Raspberry Pi

* Continued finalizing the design models for the frame and robot
> * No access to machine shop during open hours today due to limited time from classes schedules

**Unfortunately, the Raspberry Pi burnt out and overheats upon power on.**

**We are currently trying to find a replacement Raspberry Pi.**

**Our back up is to use Arduino if we cannot find a new Pi.**

***
### Day 2: Tuesday, January 12

**The previously burnt out Pi now runs at acceptable idling temperatures (reason unknown).**

<figure class="half">
  <img src="http://i.imgur.com/VsnNFAH.jpg" width=300>
  <img src="http://i.imgur.com/ZcmE1To.jpg" width=200>
</figure>

<div align="center">
  <img href="https://imgflip.com/gif/x9m6j"><img src="https://i.imgflip.com/x9m6j.gif">
</div>

* Still trying to get the motor code to work on the Raspberry Pi

> * Pi recognizes the HAT, but motor does not work
> * Trying to run different code to make the motor run
> * Motor started to make sounds after running example code that was provided by Adafruit
> * **Motor started to move after moving the wires into a different chip** 
> * One of the chips (Motor H-bridge 1 and 2) on the Pi burnt out when we had trouble the first time, which was why the motor did not run at first  


<img align="right" src="http://i.imgur.com/qBtGA7g.jpg" width="300">

* Started machining parts for frame/robot
> * Cut out most of the shapes for each individual part
> * Squared two blocks for the housing for the pulleys (outer structure)

* Still working on getting the camera code to operate properly 
> * Camera is operational, however it does not run when in OpenCV 
> * Decided to use a different camera than one purchased because it has a faster frame rate

* Setup communication between Pi and computer through Ethernet using Python's socket library

<figure class="half">
  <img src="http://i.imgur.com/xt9UtMJ.jpg" width="300"/>
  <img src="http://i.imgur.com/xXeqLLY.jpg" width="300"/>
</figure>

***
### Day 3: Wednesday, January 13

<img align="right" src="http://i.imgur.com/CamqWI9.jpg" width=300>
* Continued machining parts; finished the housing and attachments for the robot

* Mechanical Action Goals:
> * Finish machining parts - drill screw holes and mill solenoid holder
> * Assembly of frame and robot
> * Camera mount assembly

* Camera is operational and data can be transferred via ethernet (insignificant timing delays)

<img align="right" src="http://i.imgur.com/AFUsx83.jpg" height="300">

* CV Action Goals:
> * Determine what exactly needs to be sent to the Pi
> * Decode said data
> * How to send this to the motor controller  

* Motor controller on the shield burnt out because we tried to use a motor that required 4A while the HAT was only rated for 1.2A
* Received new chips that, when used together, can drive a stepper motor

* Motor Action Goals:
> * Create new circuit using the new chips to control the motor
> * Test proof of concept using new chips and then clean up wiring
> * DID NOT WORK: burnt out some diodes in the circuit


***

### Day 4: Thursday, January 14

* Motor successfully works!!
> * Wired new motor controller (L289 Breakout Board from Keyes)
> * Decided to use smaller (backup) motor that was bought because the smaller one draws less current that will not burn out the diodes on the motor controller

<img align="right" src="http://i.imgur.com/pZuyIeJ.jpg" width="250">

* Soldered relay that will drive the solenoid
> * Solenoid successfully inserted into overall circuit

* Motor Control (MC) and Computer Vision (CV) code was updated to include a number of safety checks to ensure that the motor is unharmed while in operation
> * Number of redundant checks to make sure robot does not go out of bounds or hit the edges of the axis of movement

* In any case deemed unsafe, motor controller is sent a command to kill the motor, ceasing movement
> * Specific Examples:
> * CV: If robot is within certain distance from axis of motion
> * CV: If robot is sent command to move distance over a set threshold (at one time)
> * MC: Redundancy check if number of steps for the motor is out of bounds from set threshold

***

### Day 5: Friday, January 15

* Finished 

***

## Build18 Information

Build18 is an engineering "hardware hack-a-thon" run through Carnegie Mellon University's Electrical and Computer Engineering (ECE) Department by undergraduate students where students work on a whole range of projects. Builders have one week during the specified Build Week to put together their project before the final Build18 Demo Day. 

Build Week 2016 spans from January 11-15

Demo Day is January 15, 2016 from 2-5pm in Wiegand Gym at Carnegie Mellon University

***

Please visit our webpage at:
http://nkjassal.github.io/RoboGoalie