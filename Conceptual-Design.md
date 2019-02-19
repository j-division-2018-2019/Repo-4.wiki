#  Conceptual design

## Black Box Representation

![black box](https://user-images.githubusercontent.com/47101262/52963989-41fb2f80-33c7-11e9-91d6-975b52137d3b.PNG)


## main functions of the system

1.User input and storage.

2.Carrying load on rope.

3.Detection of obstacles.

4.Placing the load.

## User interaction-system behaviour table

**1.Input system:-**

|User interaction|System Behaviour|
|-|-|
|Turns on|machine turns on|
|load info|receives the data|
|         |accepts the data|
|         |verify the data|
|         |sense the load|


**2.Carrying:-**

|User interaction|System Behaviour|
|-|-|
|        |pick the load|
|        |store the load|
|        |carry the load|

**3.Detection of obstacles:-**

|User interaction|System behaviour|
|-|-|
|         |if obstacle is present|
|         |stop working|
|         |notify user|
|user input|         |
|          |obstacle is absent|
|          |reach destination|

**4.Placing:-**

|User interaction|System behaviour|
|-|-|
|          |place load|
|          |notify user|
|user input|returns back|
|turns off|machine turns off|

## Functional Tree

![screenshot 1](https://user-images.githubusercontent.com/47116103/52967329-c487ed00-33cf-11e9-9b62-e0ad0c022b36.png)


## Glass Box Representation

![glass box](https://user-images.githubusercontent.com/47101262/52964343-13318900-33c8-11e9-9fc6-c41c38b429fa.PNG)



## Morphological Chart:-

|Sl.no|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|-|-|-|-|-|-|
|1.|Energy input|Battery|Power supply|Solar cells|  UPS  |
|2.|Sensing|IR Sensor|Microwave radar sensor|PIR|Ultrasonic sensor|
|3.|Accepting signal|Bluetooth|Wi-fi|Arduino|          |
|4.|Picking and Placing|Robotic gripper|Hook|       |
|5.|Controlling|Mobile|Laptop|Remote|
|6.|Mechanism used|Gear mechanism|Piston mechanism|Belt drive mechanism|Arm mechanism|
|7.|Indication for process completion|LED|Buzzer|Vibrate|