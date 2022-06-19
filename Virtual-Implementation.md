## 3D Model

### CASE 

### BASE 

### LID


### CHASSIS 

### WHEELS 

### DUAL SHAFT BLDC


### WHEEL AXILS 


### WHEEL ARRANGEMENT 

### INNER BOX 

### CLAMP

### COVER FOR SLOTS 

### FINAL WHEEL ARRANGEMENT 



## Circuit Diagrams 

### Sensing Load 
![LoadSensors](https://user-images.githubusercontent.com/105148107/174420147-b6ae9536-2543-451a-b3df-65caa868692f.jpg)

### Reading Destination
![ReadDestination](https://user-images.githubusercontent.com/105148107/174420186-eeaf0668-ab49-4de7-8966-773cf6220ea9.jpg)

### Object Detection

![ObjectDetection](https://user-images.githubusercontent.com/105148107/174420194-f4fefe9f-f70f-4cdc-9e43-7425ad25fd90.jpg)

### Unlocking the lid 
![FInalUnlocking](https://user-images.githubusercontent.com/105148107/174420218-1690d712-18f4-4070-a9c6-9f2d72dd359b.jpg)


## Flow Charts

### Weight Sensing
![FC_1](https://user-images.githubusercontent.com/105148107/174419816-c0670a7f-1f88-4d19-8bd2-69193c645cf4.jpg)

### Setting Destination
![FC_2](https://user-images.githubusercontent.com/105148107/174419821-9d6b5972-e2a2-4275-b373-df387f5cd374.jpg)

### Read the OTP
![FC_3](https://user-images.githubusercontent.com/105148107/174419824-b08b5007-b00b-4ee1-a006-cb8b84ccf0bf.jpg)

### Obstacle Detection
![FC_4](https://user-images.githubusercontent.com/105148107/174419827-f26faa91-a1d5-4e80-b832-15c0c7830a22.jpg)


## Algorithms

|Name of the Algorithms: WEIGHT SENSING |
|------------------------------|
|Step 1: Start|
|Step 2: Power on|
|Step 3: Open the lid|
|Step 4: Check the load|
|Step 5: If Load < 1kg Display green indication, else beep |
|Step 6: Stop|

|Name of the Algorithms: DESTINATION|
|-----------------------------------|
|Step 1: Start|
|Step 2: Read Destination|
|Step 3: Lock the lid|
|Step 4: Ask User's permission to start|
|Step 5: If user's permission is yes start the motion, else access denied|
|Step 6: Stop|

|Name of the Algorithms: OBSTACLES DETECTION|
|---------------------------------|
|Step 1: Start|
|Step 2: If obstacle detected alert (Go to step 3), else continue (Go to step 5)|
|step 3: Wait for 5 seconds|
|Step 4: Take different path|
|Step 5: If destination reached alert, else continue|
|Step 6: Stop|

|Name of the Algorithms: READ OTP|
|---------------------------------|
|Step 1: Start|
|Step 2: Read the OTP|
|Step 3: If sender's OTP is equal to receiver's OTP  Unlock the lid (Go to Step 4), else access denied|
|Step 4: Load Sensor Activated|
|step 5:Ask user's permission to close the lid|
|Step 5: If load < 0.1 Ask close the lid, else request the user to unload|
|Step 6: Return to starting point|
|Step 7: Stop|

