# Conceptual Design
##  Problem definition:
Design a scorpion Bug Bot for a newly launched museum which should be self-controlled and aesthetically looks like a scorpion. It should be portable and should last for long time with less maintenance. Dimensions of the robot should not exceed 15 x 20 x 15(l x b x h in cm) and the weight should not exceed 1 kg. Budget should not exceed Rs.4000/-. The robot should be able to move forward and backward and also it should be able to rotate 360 degrees .The front claws of the scorpion should be functioning and  it even should sting automatically when it senses anything in-front of it. And thus show the basic features of the Scorpion.

## List of inputs,outputs of the system and represent black box model:

|Sl.no.|Inputs|Outputs|
|------|------|-------| 
|01|Power supply|Mechanical energy|
|02|Charged battery|Discharged battery|
|03|Switch ON|Works accordingly|


![black boxc](https://user-images.githubusercontent.com/42495415/45261531-b39b7e80-b422-11e8-9738-1e37e57dd882.png)


## List the function of the systems:

|Sl.no.|Fnction|
|------|-------|
|01|Free movement/Motion|
|02|Hunt/ Sting|
|03|Changing the battery|

![fdbhdbs](https://user-images.githubusercontent.com/42506931/45210650-c80a3a80-b2ad-11e8-93b2-02a479be3d61.png)


list the tasks(actions performed by user)associated with each of the functions:

## 1.Free Movement:

|User Action|Machine Action|
|-----------|--------------|
|1.Switch ON|Starts moving after 10seconds|
|  |1.Moves forward for 'x' seconds|
|  |2.Takes a right turn and moves straight for 'x' seconds|
|  |3.Takes a left turn and moves straight for 'x' seconds|
|  |4.Again takes a left turn and moves straight for 'x' seconds|
|  |5.Takes a left turn and moves straight for 'x' seconds|
|  |6.Takes a right turn and moves straight for 'x' seconds|
|  |7.Takes a right turn and moves straight for 'x' seconds|
|  |8.Takes a right turn and returns to the initial position|
|  |9.Wait for 'y' seconds|
|  |10.Repeat the above cycle from step 1|


## **2.Hunt/ Sting:**
|User Action|Machine Action|
|----|--------------|
|  |1.Detects the enemy or prey(if any) through sensor|
|  |2.Goes near it|
|  |3.Stings the enemy or prey for 2 times|
|  |4.Leaves and continues the loop|

## 3.Changing The Battery:
|User Action|Machine Action|
|----|--------------|
| |1.Indication of low battery with red LED on|
| |2.Stop functioning|
|2.Changing the battery| |
| |3.Starts working|

## **Glass Box**

![123](https://user-images.githubusercontent.com/42506931/45236183-c9ad2000-b2f8-11e8-952c-d1136dee4c9b.png)


## Morphological Chart:

|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|--------|------|------|------|------|
|Walking/ Motion|klan's Mechanism![](https://upload.wikimedia.org/wikipedia/commons/6/69/F4-motion.gif)|Six Legged Mechanism![whatsapp image 2018-09-07 at 10 02 56 pm](https://user-images.githubusercontent.com/42506931/45231627-34a32a80-b2ea-11e8-815e-d660dce1ecdc.jpeg)|Jansen's Method![](https://upload.wikimedia.org/wikipedia/commons/4/41/Cardboard_Theo_Jansen_Linkage.JPG) |Wheels at the base with dummy legs can be also used for locomotion |
|Stinging|Servo motor(attached to the base) with a C shaped tail![tail](https://user-images.githubusercontent.com/42506931/45229240-efc7c580-b2e2-11e8-8bd0-c206c7dafd06.png)|Servo Motors at each point of rotation of C-shaped arm![](https://www.3ders.org/images2016/3d-printed-scorpion-robot-autonomous-stinging-tail7.jpg) |Five Bar Link Parallel Robot Mechanism![screenshot 15](https://user-images.githubusercontent.com/42506931/45234196-9f586400-b2f2-11e8-9dcc-8f91052d5223.png)|Criss-Cross arrangement: https://youtu.be/fqEUVfYwgjU|
|Switch ON/OFF|Mobile|Button/Switch at the back-end of bot|RF based control|IR based remote or even PHONE containing IR blasters can be used|
|Detection of Enemy/Prey/Obstacle)|IR Sensors![](https://upload.wikimedia.org/wikipedia/commons/d/da/Infrared_Transceiver_Circuit.jpg)|Proximity Sensors![](https://upload.wikimedia.org/wikipedia/commons/3/35/Capacitiv_Proximity_Switch.jpg)|Ultrasonic Sensor![](https://www.littlebirdelectronics.com.au/assets/full/PL-1605.jpg)|Laser Sensor or All Radiation Sensors![](https://upload.wikimedia.org/wikipedia/commons/a/a4/All_radiation_sensors.jpg)|
|Gripper(Claws)|Two Finger Gripper![screenshot 19](https://user-images.githubusercontent.com/42506931/45235346-34a92780-b2f6-11e8-9c18-8c21300d4cb6.png)|Parallel Finger Gripper![screenshot 20](https://user-images.githubusercontent.com/42506931/45235577-ecd6d000-b2f6-11e8-915b-21290a22a996.png)|

## **Designs Based on Morphological Chart Combination**

## Design 1:

* Criss-Cross arrangement for Stinging.
* Button at the back of tail for Switching ON/OFF.
* Klan's Mechanism for Locomotion.
* Two Finger Mechanism for Claws.
* Ultrasonic sensor for Detection of Enemy/Prey/Obstacle

![scorpion design1](https://user-images.githubusercontent.com/42495415/45581965-580b3e00-b8c5-11e8-814f-b8dd67e32ffc.jpg)



The figure shows the side view of the bot.Here we have used criss-cross mechanism for stinging which we had seen in YouTube.It consists of criss-cross arrangement that expands and contracts linearly. Also we have considered RF sensors for switching ON/OFF so that we don't have to touch the bot or else it will sting. We have used klan's mechanism for motion of the bot.

## Design 2:

* Four bar link parallel mechanism for stinging.
* IR based remote system for switching ON/OFF.
* Jansen's mechanism for locomotion.
* Parallel finger mechanism for claws.
* Laser Sensor for detection of Enemy/Prey.

![scorpion design2](https://user-images.githubusercontent.com/42495415/45581966-5f324c00-b8c5-11e8-82ba-dbf871c72f2f.jpg)
[Design 2]

The figure shows a side view of the bot where four legs on one side are run by Jansen's method and the stinging is controlled by a five bar link parallel mechanism. To avoid stinging of the bot during Switching OFF IR based system is used for switching ON/OFF. Also parallel finger mechanism is used as claws.  

## Design 3:

* Six-legged mechanism for motion.
* Bluetooth sensor for switch ON/OFF.
* IR Sensor for Detection of Enemy/Prey.
* C-shaped arm attached to the base with servo motor.
* Two finger gripper for claws

![scorpion desing3](https://user-images.githubusercontent.com/42495415/45581969-678a8700-b8c5-11e8-83a1-d85cc9111a58.jpg)
[Design 3]

The figure shows an aerial view of the bot. On the base plates there are three thin metal plates. The three metal plates are linked as shown in the figure. The central plate is linked with a stepper motor such that an alternate backward and forward motion is produced when the motor is switched ON.This alternate motion causes all the legs on both sides to move so that the bot has some motion. Two finger mechanism is used for claws. Also to avoid stinging during turning OFF the bot, we have used bluetooth module for turning ON/OFF.Ultrasonic sensors in the front is used for detection purposes.Also  C-shaped arm attached to the base with servo motor is used in stinging.




## Design 4:

* Servo Motors at each point of rotation of C-shaped arm for stinging.
* RF based sensor for switching ON/OFF.
* Proximity sensor for detection of Enemy/Prey.
* Wheels at the base for locomotion.
* Two finger gripper for claws.


![scorpion design 4](https://user-images.githubusercontent.com/42495415/45581977-7e30de00-b8c5-11e8-8b02-d4de735fe3e0.jpg)

[Design 4]

The figure shows the scorpion bot with 4 wheels at the base and the legs are dummy.The tail consists of servo motors at each point of rotation of the tail. Detection function is executed by proximity sensors and claws are represented by two finger mechanism. Also to avoid stinging during switching OFF, button is fixed at tail-end or the back of the bot.
















