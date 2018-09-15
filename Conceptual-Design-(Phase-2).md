# **Conceptual Design (phase 2):**

## **Design Idea 1:**

![scorpion design1](https://user-images.githubusercontent.com/42495415/45581965-580b3e00-b8c5-11e8-814f-b8dd67e32ffc.jpg)

* Criss-Cross arrangement for Stinging.
* Button at the back of tail for Switching ON/OFF.
* Klan's Mechanism for Locomotion.
* Two Finger Mechanism for Claws.
* Ultrasonic sensor for Detection of Enemy/Prey/Obstacle


## **Design Idea 2:**

![scorpion design2](https://user-images.githubusercontent.com/42495415/45581966-5f324c00-b8c5-11e8-82ba-dbf871c72f2f.jpg)

* Four bar link parallel mechanism for stinging.
* IR based remote system for switching ON/OFF.
* Jansen's mechanism for locomotion.
* Parallel finger mechanism for claws.
* Laser Sensor for detection of Enemy/Prey.

## **Design Idea 3:**

![scorpion desing3](https://user-images.githubusercontent.com/42495415/45581969-678a8700-b8c5-11e8-83a1-d85cc9111a58.jpg)

* Six-legged mechanism for motion.
* Bluetooth sensor for switch ON/OFF.
* IR Sensor for Detection of Enemy/Prey.
* C-shaped arm attached to the base with servo motor.
* Two finger gripper for claws

## **Design Idea 4:**

![scorpion design 4](https://user-images.githubusercontent.com/42495415/45581977-7e30de00-b8c5-11e8-8b02-d4de735fe3e0.jpg)

* Servo Motors at each point of rotation of C-shaped arm for stinging.
* RF based sensor for switching ON/OFF.
* Proximity sensor for detection of Enemy/Prey.
* Wheels at the base for locomotion.
* Two finger gripper for claws.

## **Below are the identified and prioritised Objectives:**

1.Asthetics

2.Safety(while switching off)

3.Fully Automatic & Wireless

4.a.Free Motion

4.b.Sensing & Stinging

5.Portability


## **Assign weightage for stated objectives:**

(On the scale of10)

|Objectives|Weightage|
|----------|---------|
|Asthetics|09 |
|Safety| 07|
|Fully Automatic & Wireless|06|
|Free Motion|05|
|Sensing & Stinging|05 |
|Cost|03|
|Portablility|02|

## **PUGH Chart**

Considering D.Idea 3 as Datum,


|Objectives|Design 1|Design 2|Design 3|Design 4|
|----------|--------|--------|--------|--------|
|Asthetics|0|0 |DATUM|0 |
|Safety| + | - |DATUM | 0 |
|Fully Automatic & Wireless|0 |0 |DATUM |0 |
|Free Motion|++ |+ |DATUM |-- |
|Sensing & Stinging|++ |- |DATUM |-- |
|Portable|+ |0 |DATUM |0 |
|+ Score|29 |5 |DATUM |0 |
|- Score|0 |-12 |DATUM|-20 |
|Total|29 |-7 |DATUM |-20 |

The best concept selected is Design 1

## **Justification**

|Design No.|Objectives|Score|Justification|
|----------|----------|-----|-------------|
|1|Asthetics|0 |All the models can be externally covered by a a cover and hence asthetics can be same for all model  |
|1|Safety|+|Since it has a button at the back of tail it would be comfortable to switch it ON/OFF without getting stinged but when compared to other models which have wireless mode of  switching ON/OFF it is  less  reliable.|
|1|Fully Automatic & wireless|0 |All models are fully automatic and wireless. |
|1|Free Motion|++ |Klan's mechanism is used widely and reliable; There are only 2 DC geared motors used  |
|1|Sensing & Stinging|++|Though sensors are equally capable but the  criss-cross stinging mechanism is very fast and accurate than the C-shaped with DC geared motor| 
|1|Portable|+ |Since it doesn't has any of the remote controlled system it can be considered as a single system as can be carried without losing any of the parts|
|----------|----------|-----|-------------|
|----------|----------|-----|-------------|
|2|Asthetics|0 |All the models can be externally covered by a a cover and hence asthetics can be same for all model |
|2|Safety|-|Though it has wireless mode of  switching ON/OFF IR remote has a very short range & should be operated in a particular direction for message transmission  |
|2|Fully Automatic & wireless|0 |All models are fully automatic and wireless. |
|2|Free Motion|+ |Jansen's mechanism a little bit more complicated than klan's mechanism but still good than six legged wherein it is lot slower & rugged.|
|2|Sensing & Stinging|-|In both designs the stinging mechanisms are good as such.But the Laser sensor used in design 1 is lot  costlier . |
|2|Portable|0 |Since its has a remote based system there is a possibility of losing the remote |
|----------|----------|-----|-------------|
|----------|----------|-----|-------------|
|4|Asthetics|0 |All the models can be externally covered by a a cover and hence asthetics can be same for all model |
|4|Safety| 0|Since bluetooth mode of message transmission comes under RF based transmission & are both wireless; Both are equally safe|
|4|Fully Automatic & wireless|0 |All models are fully automatic and wireless. |
|4|Free Motion|-- |Since Asthetics is the first priority; Using a wheel system destroys all the asthectic part of the robot. Also it can't run over sand/slippery surface|
|4|Sensing & Stinging|--|The stinging mechanism described in design 4 requires more than 2 DC geared motors.Which makes the model lot bulkier  which we don't want. |
|4|Portable|0 |Since its has a remote based system there is a possibility of losing the remote  |
|----------|----------|-----|-------------|

# **Clustering of glass box**


![glass box1](https://user-images.githubusercontent.com/42495415/45581644-b7fee600-b8bf-11e8-8f7e-f92dad8e750b.png)

## **Identifying the sub-systems**
* Walking Unit
* Stinging Unit
* Power supply Unit

## **Interactions between the sub-systems:** 
|Unit|Interaction|Power supply Unit|Stinging Unit|
|----|-----------|-----------------|-------------|
|Walking Unit|Material|NO|NO|
|Walking Unit|Data|NO|YES|
|Walking Unit |Energy|YES|NO|
|Walking Unit |Spatial|NO|YES|

* Walking needs energy which is given by the power supply unit.
* The robot should not stinging simply while walking so it needs a program.
* The sting(tail) in placed on the body.


|Unit|Interaction|Power supply Unit|Walking Unit|
|----|-----------|-----------------|------------|
|Stinging Unit|Material|NO|NO|
|Stinging Unit|Data|NO|YES|
|Stinging Unit |Energy|YES|NO|
|Stinging Unit |Spatial|NO|YES|

* The robot should not stinging simply while walking so it needs a program.
* The robot needs energy to sting which is given by the power supply unit.
* The sting(tail) in placed on the body.


|Unit|Interaction|Walking Unit|Stinging Unit|
|----|-----------|------------|-------------|
|Power Supply Unit |Material|NO|NO|
|Power Supply Unit |Data|NO|NO|
|Power Supply Unit |Energy|YES |YES |
|Power Supply Unit |Spatial|NO |NO |

* Energy should be given to the robot to walk.
* Energy should be given to the robot to sting. 

## **Flow Chart**

Flow chart for functions:


![flow 1](https://user-images.githubusercontent.com/42506931/45581996-f8f9f900-b8c5-11e8-83f3-a9d766809173.png)


Flow chart for Sub-Systems



![flow 2](https://user-images.githubusercontent.com/42506931/45582004-09aa6f00-b8c6-11e8-8dd5-f2f30b1b7db0.png)





