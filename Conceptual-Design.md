#  Conceptual design

## main functions of the system

1.User input and storage.

2.Carrying load on rope.

3.Detection of obstacles.

4.Placing the load.

**User interaction-system behaviour table**

**1.Input and storage:-**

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