# Identified and Prioritised Objectives

1. Compact
2. Light Weight
3. Speed
4. Safety

## Weightage for objectives

|Objectives|Weightage|
|-|-|
|Compact|9|
|Light Weight|7|
|Speed|6|
|Safety|4|

# PUGH Chart

|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|-|-|-|-|-|-|
|Compact|9|Datum|+|0|-|
|Light Weight|7|Datum|+|++|-|
|Speed|5|Datum|-|+|++|
|Safety|4|Datum|-|+|-|
|+ Score||0|16|24|12|
|- Score||0|-10|0|-20|
|Total||0|6|24|-8|

The best concept selected is Design idea 3.


## Justifications 
|Design Idea No.|Objective|Score|Justification|
|-|-|-|-|
|1|Compact|0|Datum| 
| |Light Weight|0|Datum|
| |Speed|0|Datum|
| |Safety|0|Datum|
|2|Compact|+1|Is small in size as compared to datum.| 
| |Light Weight|+1|Easy to carry.|
| |Speed|-1|Due to friction, speed varies accordingly.|
| |Safety|-1|Not user-friendly.|
|3|Compact|0|It is comparable.| 
| |Light Weight|+2|Easy to carry and to handle the machine.|
| |Speed|+1|Distance covered through clamps increases the speed.|
| |Safety|+1|It is user-friendly.|
|4|Compact|-1|Differs in size as compared to datum.| 
| |Light Weight|-1|Heavy to carry as compared to datum.|
| |Speed|+2|Distance covered in scissor mechanism increases the speed.|
| |Safety|-1|Not user-friendly.|

# Sub Systems

![subsystem1](https://user-images.githubusercontent.com/47101262/53620651-b761ce00-3c19-11e9-9eda-71edc1ef6f1d.PNG)


# Identified Sub Systems list: 

|Sl No.|Sub System Name|Owners|
|-|-|-|
|1|User Interface Unit|Nazmeen Maldar|
|2|Moving Unit|Adarsh Nara|
|3|Load Carrying Unit|Goutam Pujar|

## Sub System 1

||Sub System 2|Sub System 3|
|-|-|-|
|Energy Interaction|0|0| 
|Data Interaction|1|1| 
|Material Interaction|0|0| 
|Spatial Interaction|0|0| 

Explanation: Between User Interface Unit,Moving Unit and Load carying Unit,we see the following observations:

1.Data flows (i.e., user input for movement) from User Interface Unit to Moving Unit. 

2.Data flows (i.e., user input for picking and unpicking load) from User Interface Unit Load Carrying Unit.

## Sub System 2

||Sub System 1|Sub System 3|
|-|-|-|
|Energy Interaction|0|0| 
|Data Interaction|1|0| 
|Material Interaction|0|0| 
|Spatial Interaction|0|1| 

Explanation:Between User Interface Unit,Moving Unit and Load carying Unit,we see the following observations:
 
1.Data flows (i.e,movement and detecting obstacle) from Moving Unit to User Interface unit. 

2.Both Moving and Load Carrying Unit are inter-connected hence Spatial interaction is observed (i.e., ) from Moving Unit to Load Carrying Unit.

## Sub System 3

||Sub System 1|Sub System 2|
|-|-|-|
|Energy Interaction|0|0| 
|Data Interaction|1|0| 
|Material Interaction|0|0| 
|Spatial Interaction|0|1| 

Explanation:Between User Interface Unit,Moving Unit and Load carying Unit,we see the following observations:

1.Data flows (i.e,information of picking and unpicking of load) from Load Carrying unit to User Interface unit. 

2.Both Load Carrying unit and Moving Unit are inter-connected hence Spatial interaction is observed.




