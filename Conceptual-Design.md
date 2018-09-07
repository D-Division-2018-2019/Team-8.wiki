# Conceptual Design
##  Problem definition:
Design a scorpion Bug Bot for a newly launched museum which should be self-controlled and aesthetically looks like a scorpion. It should be portable and should last for long time with less maintenance. Dimensions of the robot should not exceed 15 x 20 x 15(l x b x h in cm) and the weight should not exceed kg. Budget should not exceed Rs.4000/-. The robot should be able to move forward and backward and also it should be able to rotate 360 degrees .The front jaws of the scorpion should be functioning and  It even should sting automatically when it senses anything in-front of it. And thus show the basic features of the Scorpion.

## List of inputs,outputs of the system and represent black box model:

|Sl.no.|Inputs|Outputs|
|------|------|-------| 
|01|Power supply|Mechanical energy|
|02|Charge battery|Discharge battery|
|03|Switch on|Works accordingly|

## List the function of the systems:

|Sl.no.|Fnction|
|------|-------|
|01|Free movement/Motion|
|02|Hunt|
|03|Changing the battery|

list the tasks(actions performed by user)associated with each of the functions:
Free movement:

|user action|machine action|
|-----------|--------------|
|1)switch on|starts moving after 10seconds|
|  |1)moves forward for x seconds|
|  |2)takes a right turn and moves straight for x seconds|
|  |3)takes a left turn and moves straight for x seconds|
|  |4)again takes a left turn and moves straight for x seconds|
|  |5)takes a right turn and moves straight for x seconds|
|  |6)takes a right turn and moves straight for x seconds|
|  |7)takes a right turn and moves straight for x seconds|
|  |8)wait for y seconds|
|  |repeat the above cycle|


Hunt:

|user action|machine action|
|----|--------------|
|  |1)detects the enemy or prey through sensor|
|  |2)goes near it|
|  |3)stings the enemy or prey for 2 times|
|  |4)leaves and continues the loop|

