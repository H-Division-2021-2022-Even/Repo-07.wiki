# Morphological Chart and Concept Generation 
## List Of Functions 

| Sl No. | Function from User perspective | Function from Designer Perspective |
|--------|--------------------------------|------------------------------------|
|1|Loading the items |Checking the load limit|
|2|Switching On the bot| Opening the lid|
|3||Lock the lid after gaining some particular speed|
|4||Asking user for the destination|
|5||Displaying the distance to be travelled|
|6||Displaying the distance which could be covered with remaining charge|
|7||Alerting when the bot is about to move|
|8||Alert the user regarding the hurdles|
|9||Alert the user if an unknown person picks the bot during the travel|
|10||Alert the user after reaching the destination|
|11||Alert the user after getting back .|
|12||Unlock the lid after reaching the destination|
|13||Get back to the starting point after delivering the item|

## Morphological Chart 

|Sl no.| Sub-function |Means 1| Means 2| Means 3| Means 4 | Means 5|
|------|-------------|-------|--------|--------|---------|--------|
|1|Opening the lid|![lid1](https://user-images.githubusercontent.com/105148107/169849462-635026d1-01ea-46b4-87e4-b2a48e9ef538.jpg)|![lid](https://user-images.githubusercontent.com/105148107/169849557-9d1ce9f2-e6a9-4b03-95b1-2ad6d1875c98.jpg)|![lid3](https://user-images.githubusercontent.com/105148107/169849621-50feb7ab-acdc-4cfc-b3a2-236defaf1842.jpg)|![roler](https://user-images.githubusercontent.com/105148107/169849659-5ac16078-0362-4c89-a9de-6d830a6b36dd.jpg)|![loler](https://user-images.githubusercontent.com/105148107/169849707-4640e755-e1e1-46b5-8576-d0f23ab15cd7.jpg)|
|2|Checking the load limit| Using the principle of weighing machine|![load sensor](https://user-images.githubusercontent.com/105148107/169850026-624109d2-7068-45b3-bdf2-0e3a394ecd88.jpg)Load sensor| Manually estimate  the weight of the load|![strain gauge](https://user-images.githubusercontent.com/105148107/169850316-3886f07b-82be-4ff9-b220-74284be42f82.jpg)Strain gauge|![Modudle SEN0160](https://user-images.githubusercontent.com/105148107/169850366-5e3de297-10eb-4e64-bb6c-28cc175251b4.jpg)Module Sen0160|
|3|Ask user for destination|Ask the user for the destination in the app|![drone-controller](https://user-images.githubusercontent.com/105148107/169850816-c0303890-476e-4485-b7ec-6ce1cc273a03.jpg)Remote controlled |Entering the Global Coordinates in the bot and deciding the destination |Creating Personalized coordinate system just for the area in the industries|Creating personalized paths in the area of the industry so that the bot can use that path to reach its destination|
|4|Display distance which could be travelled with remaining charge|![led screen](https://user-images.githubusercontent.com/105148107/169851214-eee36b9e-3050-4b77-b4d9-dff279d7fd49.jpg)Display on LED screen graphically|![led screen](https://user-images.githubusercontent.com/105148107/169852646-5bad0ab4-83e0-41d0-bc49-41056a86c8b3.jpg)Display on LED screen graphically|![graphically on app](https://user-images.githubusercontent.com/105148107/169852808-094c35dc-bae3-4e54-a07f-79bf6c6f02b4.jpg)Graphically on app|![percentage mobile](https://user-images.githubusercontent.com/105148107/169851496-cddd3b8e-e8be-4ea6-ae67-84a20f1aa9a0.jpg)Percentage system in app|![charge](https://user-images.githubusercontent.com/105148107/169851563-94c80635-34ed-45de-9871-f0a497085aca.jpg)RGB system|
|5|Locking system|manually lock the Lid|![normal mobile](https://user-images.githubusercontent.com/105148107/169853044-30d9e5c6-8a2d-4444-92d7-dbdc22519c43.jpg)APP|After reaching a perticular Speed the lid of the bot should be locked automatically |![IR sensor](https://user-images.githubusercontent.com/105148107/169853164-3bd69333-c31f-4c38-bc93-bf7f86b0ccde.jpg)IR sensor|![photoelectric sensor](https://user-images.githubusercontent.com/105148107/169853204-10648d0e-9b35-42e0-af5e-90ead0bac781.jpg)Photoelectric sensors|
|6|Obstacle detection|![IR sensor](https://user-images.githubusercontent.com/105148107/169853332-cb17709c-ad89-45f6-a6c4-82ca1222bf8a.jpg)IR Sensor|![Ultrasonoc sensor](https://user-images.githubusercontent.com/105148107/169853395-59ab749e-d124-4d25-864d-eba27aeaf79b.jpg)Ultrasonic Sensor|![Radar](https://user-images.githubusercontent.com/105148107/169853456-07e118eb-ac44-4fd8-8830-846c2dbb52d9.jpg)Radar|![thermal sensor](https://user-images.githubusercontent.com/105148107/169853524-f85d80b6-1d7d-4fa7-b102-ac70dfe1c43c.jpg)Thermal|![LIdar](https://user-images.githubusercontent.com/105148107/169853579-1349ce47-6102-4361-9943-1ca954a1c02c.jpg)LIDAR|
|7|Theft detection|![ir camera2](https://user-images.githubusercontent.com/105148107/169853737-e22bd08c-f0da-4662-b4e1-75c42238feed.jpg)IR camera|![Ultrasonoc sensor](https://user-images.githubusercontent.com/105148107/169853802-a5a6cf82-dbcb-484b-96c0-73bba54fb2ad.jpg)Ultrasonic Sensors|![Radar](https://user-images.githubusercontent.com/105148107/169853884-9601df33-8856-4e9f-93c0-f90544cf3509.jpg)Radar|![thermal sensor](https://user-images.githubusercontent.com/105148107/169853957-332dfac3-54c7-443c-b665-8a9085d5c014.jpg)Thermal Sensors |![LIdar](https://user-images.githubusercontent.com/105148107/169854030-85b6efca-70b6-423d-a957-02d100caf360.jpg)LIDAR|
|8|Alert when the bot has reached|![WhatsApp Image 2022-05-18 at 12 05 41 PM](https://user-images.githubusercontent.com/105148107/169854121-0e24aa4a-cd28-462e-8a9a-3ec68a57175e.jpg)APP|![Camera](https://user-images.githubusercontent.com/105148107/169854199-4a016275-6fdc-4c2b-b020-cdb547d67ddc.jpg)Camera|Manually check the arrival of the bot |![Voice alert](https://user-images.githubusercontent.com/105148107/169854294-55ac3333-2f67-45d8-97a7-bef1be4072c3.jpg)voice system|![Buzzer](https://user-images.githubusercontent.com/105148107/169854352-efcd2abe-a36d-445b-bbef-c0c17850184d.jpg)Buzzer|
|9|Alert after coming back|Alert the user on the app after returning back |![led2](https://user-images.githubusercontent.com/105148107/169854516-045d17dd-1f2c-43fd-be37-b62bc457385f.jpg)Display screen|![Buzzer](https://user-images.githubusercontent.com/105148107/169854588-3e6f4f45-4d78-4e4b-a48c-a791fbfc9d55.jpg)Buzzer|Manually check the returning of the bot |![Voice alert](https://user-images.githubusercontent.com/105148107/169854893-ebddbaa1-efb7-485b-ab0e-e6aa050aad17.jpg)Voice alert|

## Function Tree


![funxn tree](https://user-images.githubusercontent.com/105148107/169855463-7147e7a0-23de-4145-bec2-6ea1422300eb.png)






























