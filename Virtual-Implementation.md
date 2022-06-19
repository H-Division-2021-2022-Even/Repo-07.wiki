## 3D Model

### CASE 
![case](https://user-images.githubusercontent.com/105162595/174498134-faac59a1-ce7a-4886-a02f-18c4d7707e42.png)

### BASE
 ![base](https://user-images.githubusercontent.com/105162595/174498144-a3cc2caf-da28-4660-ae84-5e61f2f38a8b.png)

### LID
![lid](https://user-images.githubusercontent.com/105162595/174498159-3f94c82d-20fb-4c7d-98c1-9cca38d2047f.png)

### CHASSIS 
![chassis](https://user-images.githubusercontent.com/105162595/174498167-359b9e80-f023-471e-9347-29570f6f222b.png)

### WHEELS 
![wheels](https://user-images.githubusercontent.com/105162595/174498176-c384a5c7-e809-4d95-9699-c8bb669950fc.png)

### DUAL SHAFT BLDC
![Motor](https://user-images.githubusercontent.com/105162595/174498188-22b93a52-4279-4993-9834-f937e0078af1.png)

### WHEEL AXILS 
![Axialfinal](https://user-images.githubusercontent.com/105162595/174498195-fa7b6d4d-6c9c-4890-bcc6-246b22fd18bb.png)

### WHEEL ARRANGEMENT 
![WheelsBldc](https://user-images.githubusercontent.com/105162595/174498203-9fe47995-aeb3-404f-ba23-6efe707dbaa9.png)

### INNER BOX 
![innerbox](https://user-images.githubusercontent.com/105162595/174498210-2e2d22ec-2da8-42b1-a78f-162f9c7bf1c2.png)

### CLAMPS
![Clamp](https://user-images.githubusercontent.com/105162595/174498235-c7973cc3-c835-4c44-8c77-7f25b6da061d.png)

### COVER FOR SLOTS 
![Cover](https://user-images.githubusercontent.com/105162595/174498245-3360b7b4-a104-4e24-ac2e-b182d6456e8b.png)

### FINAL WHEEL ARRANGEMENT 
![finalbasewithwheels](https://user-images.githubusercontent.com/105162595/174498256-56fc91c4-1557-46d4-a7a4-3a53372adf3f.png)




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

## BILL OF MATERIALS
|Sl no.| Material | Description | Quantity |
|------|----------|-------------|----------|
|1| Camera | 5MP Camera Module | 1|
|2|Wires ||Based on Requirements |
|3|Micro-controller | Arduino MEGA | 1|
|4|Bread Board |Large Size| 2|
|5|Sensors | IR Sensors| 2|
|6|Motor Driver ||1|
|7|Antenna and controller ||1|
|8|Actuators | Servo Motor |1|
|||Dual Shaft BLDC |1|
|9|Nuts And Bolts | |Based on the requirements|
|10|LED screen ||1|
|11|Indicators | LED bulbs|3|
|12|Buzzer||2|
|13|Wheels||4|
|14|Battery ||1|
|15|Bearing|Roller Bearings |4|
|16|LED Straps | |1|
|17|Bluetooth module | |1|