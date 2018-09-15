# **Product Architecture**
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





Flow chart for Sub-Systems









