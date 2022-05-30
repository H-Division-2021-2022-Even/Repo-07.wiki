 ## SUBSYSTEM LIST
  |SL.NO|Subsystem|
  |-------|-------|
   1|Delivery unit|
   2|Security unit|
   3|Sensing unit|
   4|alerting unit|
  

## SUBSYSTEM INTERACTIONS

|Subsystem 1|Subsystem 2|Subsystem 3|Subsystem 4|
|-----------|-----------|-----------|-----------|
Spatial|-|-|-|
Data|Yes|-|-|
Material|-|-|Yes|

|Subsystem 2|subsytem 1|subsytem 3|subsytem 4|
|-----------|----------|----------|-----------|
Spatial|-|-|-|
Data|Yes|Yes|-|
Material|-|-|-|


|subsystem 3|subsytem 1|subsytem 2|subsytem 4|
|----------|----------|-----------|----------|
Spatial|-|-|-|
Data|Yes|Yes|Yes|
Material|-|-|-|


|subsystem 4|subsytem 1|subsytem 2|subsytem 3|
|----------|----------|-----------|----------|
Spatial|Yes|-|-|
Data|Yes|Yes|Yes|
Material|-|-|-|



## PUGH CHART

|DESIGN OBJECTIVES|WEIGHTS|DESIGN-1|DESIGN-2|DESIGN-3|DESIGN-4|DESIGN-5|
|-----------------|-------|--------|--------|--------|--------|--------|
BATTERY BACKUP|7|++|++|-|-|DATUM|
EASE OF USE   |7|++|+|+|++|DATUM|
PORTABLITY  |10|++|+|+|+|DATUM|
COST-EFFECTIVE|7|+|+|+|+|DATUM|
SAFETY|8|++|0|+|+|DATUM|
SPACE|8|+|++|-|-|DATUM|
INSTALLATION|5|++|+|++|++|DATUM|
AESTHETICS|5|++|+|++|++|DATUM|
MAINTAINANCE|3|++|++|++|++|DATUM|
SCORE(+)||105|78|50|64|0|
SCORE(-)||0|0|-15|-8|0|
TOTAL||89|78|35|63|0|

## JUSTIFICATION
|DESIGN.NO|OBJECTIVE|SCORE ALLOCATED|JUSTIFICATION FOR THE SCORE|
|---------|---------|---------------|---------------------------|
1|BATTERY BACKUP|14|The base of the container is dedicated to the battery|
||EASE OF USE|14|The lid is conventional which is much easier to use|
||PORTABLITY|20|Its tiny and makes it the most portable design|
||COST EFFECTIVE|7|Its simple and elegant design makes it cost effective|
||SAFETY|0|The sensors used are user friendly and are not harmful for humans|
||SPACE|8|The top of the bot is dedicated for space, hence has more space compared to the datum|
||INSTALLATION|10|Its simple and easy design makes it more easily installable| 
||AESTHETICS|10|Its simple and elegant design makes it good looking|
||MAINTAINANCE|6|Its is easy to maintain|
2|BATTERY BACKUP|14|The base of the container is dedicated to the Battery |
||EASE OF USE|10|Its simple and cuboidal body makes it the most portable design |
||PORTABLITY|10|Its tiny and makes it the most portable design|
||COST EFFECTIVE|7|Its simple and elegant design makes it cost effective|
||SAFETY|8|The sensors used are user friendly and are not harmful for humans|
||SPACE|16|The top of the bot is dedicated for space, hence has more space compared to the datum|
||INSTALLATION|5|Its simple and easy design makes it more easily installable|
||AESTHETICS|5|Its unique and elegant design makes it good looking|
||MAINTAINANCE|6|Its is easy to maintain|
3|BATTERY BACKUP|-7|comparitively less space allocated for the battery |
||EASE OF USE|7|Its roller type lid is easy to operate|
||PORTABLITY|10|Its simple makes it the most portable design|
||COST EFFECTIVE|7|Its simple and elegant design makes it cost effective|
||SAFETY|0|The sensors used are user friendly and are not harmful for humans|
||SPACE |-8|Its compact design allows less space to store the user's items|
||INSTALLATION|10|Its compact and easy design makes it more easily installable|
||AESTHETICS|10|Its simple and elegant design makes it good looking|
||MAINTAINANCE|6|its is easy to maintain|
4|BATTERY BACKUP|-7|comparitively less space allocated for the battery |
||EASE OF USE|14|The sliding lids makes operation easy for the users|
||PORTABLITY|10|Its compact design allows less space to store the user's items|
||COST EFFECTIVE|7|Its simple and elegant design makes it cost effective|
||SAFETY|0|The sensors used are user friendly and are not harmful for humans|
||SPACE|-8|Its compact design allows less space to store the user's items|
||INSTALLATION|10|Its compact and easy design makes it more easily installable|
||AESTHETICS|10|Its simple and elegant design makes it good looking|
||MAINTAINANCE|6|Its is easy to maintain|

## Product Architecture
### FUNCTION CLUSTER
|Delivery System | Security Unit | Sensing Unit |Alerting Unit |
|----------------|---------------|--------------|--------------|
|Open Lid|Display Distance |Locking the lid after gaining particular speed|Alert the stop of the motion|
|Check the load limit|Display distance which could be Covered with the remaining charge|locking the after gaining particular speed|Alert the start of the motion|
|Asking using for the destination|||get back to the starting point of delivering the item|
|Unlocking the lid after reaching the destination|||Alert the user regarding the hurdles|

