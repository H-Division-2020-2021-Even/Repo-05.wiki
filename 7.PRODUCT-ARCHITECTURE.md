# PRODUCT ARCHITECTURE
## function tree




![function tree](https://user-images.githubusercontent.com/83591501/120917675-1ef70580-c6ce-11eb-8d8d-7fbc22d1d8b5.png)
## SUB SYSTEMS
1. casing
2. movement of the bot 
3. detecting the obstacles
## INTERACTION BETWEEN THE SUB SYSTEMS
### WITH MOVEMENT UNIT
|INTERACTIONS |OBSTACLE DETECTION UNIT|CASING UNIT| JUSTIFICATION|
|-------------|-----------------------|-----------|--------------|
|MATERIAL|NO|NO|There is no kind of material interaction in both obstacle detection and  unit .|
|ENERGY|NO|NO|There is no energy transfer among each other units of the bot.Hence interaction of energy in sub system units is null.|
|DATA|yes|YES |YES, certainly the data tranfer will happen in all the units of bot .Data transfer mainly happens when the control unit of the bot senses any obstacle and hence the data is tranfered to both the casing and movement unit to act accordingly |
|SPATIAL| YES|NO| Surely,there is spatial interaction in the movement unit .due to this spatial interaction , the bot helps itself to align in a proper way|

### WITH CASING UNIT
|INTERACTIONS |OBSTACLE DETECTION UNIT|MOVEMENT UNIT| JUSTIFICATION|
|-------------|-----------------------|-----------|--------------|
|MATERIAL|NO|NO|There is no kind of material interaction in both obstacle detection and movement unit .|
|ENERGY|NO|NO|There is no energy transfer among each other units of the bot. Hence interaction of energy in sub system units is null.|
|DATA|YES|YES |YES, certainly the data trasnfer will happen in all the units of bot.Data transfer mainly happens when the control unit of the bot senses any obstacle and hence the data is transfered to both the casing and movement unit to act accordingly |
|SPATIAL| YES|YES| Surely,there is spatial interaction in the movement unit .due to this spatial interaction , the bot helps itself to align in a proper way|

### WITH OBSTACLE DETECTION UNIT
|INTERACTIONS |MOVEMENT UNIT |CASING UNIT| JUSTIFICATION|
|-------------|-----------------------|-----------|--------------|
|MATERIAL|NO|NO|There is no kind of material interaction in both casing and movement unit .|
|ENERGY|NO|NO|There is no energy transfer among each other units of the bot. Hence interaction of energy in sub system units is null.|
|DATA|YES|NO |YES, certainly the data transfer will happen in all the units of bot.Data transfer mainly happens when the control unit of the bot senses any obstacle and hence the data is transfered to both the casing and movement unit to act accordingly |
|SPATIAL| NO |YES| Surely,there is spatial interaction in the movement unit .due to this spatial interaction , the bot helps itself to align in a proper way|