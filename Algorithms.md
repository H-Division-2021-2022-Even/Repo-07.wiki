|Name of the Algorithms: WEIGHT|
|------------------------------|
|Step 1: Start|
|Step 2: Power on the machine|
|Step 3: Open the lid|
|Step 4: Check the load|
|Step 5: Read the load|
|Step 6: If Load > 1kg Display green indication, else make beep sound
|Step 7: Stop|

|Name of the Algorithms: DESTINATION|
|-----------------------------------|
|Step 1: Start|
|Step 2: Read Destination|
|Step 3: Lock the lid|
|Step 4: Ask User permission to start|
|Step 5: If user's permission is yes start the motion, else access is denied|
|Step 6: Stop|

|Name of the Algorithms: SCAN CODE|
|---------------------------------|
|Step 1: Start|
|Step 2: Scan the code|
|Step 3: If sender code is equal to receiver code (Goto Step 4) Unlock the lid, else access denied|
|Step 4: Load Sensor Activated|
|Step 5: If load < 0.1 Ask user for permission to close the lid, else ask user to unload|
|Step 6: Return|
|Step 7: Stop|

|Name of the Algorithms: OBSTACLES|
|---------------------------------|
|Step 1: Start|
|Step 2: If obstacle comes alert (Goto step 3), else continue (Goto step 5)|
|step 3: Wait for 5 seconds|
|Step 4: Take different path|
|Step 5: If destination reached alert, else continue|
|Step 6: Stop|
