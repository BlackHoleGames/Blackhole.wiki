### Normal: Flying prefabs

***

### Inner: Tube Sections

Sometimes in the game the player will enter in a section of the map within somekind of structure, dodging walls and more

**How it works:**
* The sections come faster to the player over the Y-axis 
* There will be always 4 or more sections in front of the player
* when a section passes completely the 0,0,0, spawns a new section in 0,400,0 (with the desired rotation)
* the passed section will be deleted in 0,-100,0


The tube map is composed by 4 types of sections:
* **Clean:** Just the structure
* **Wall:** Half way blocked by a wall
* **Bridge:** Small structure crosses through the middle
* **Hole:** All the section closes to a small hole

_Can be found in Assets/Map_

### Properties (Unity u):
* 100 units long in Y-axis
* Can rotate each 45 degrees in Z-axis

![](https://image.ibb.co/cpf3ZJ/TubeMapY.jpg)

**Rotation Screens:**

![](https://image.ibb.co/cM1JZJ/Tube_Map_R1.jpg)
![](https://image.ibb.co/kap5EJ/Tube_Map_R2.jpg)
![](https://image.ibb.co/iJpBod/Tube_Map_R3.jpg)
![](https://image.ibb.co/bPTFEJ/Tube_Map_R4.jpg)



**Note:** There will be more Clean sections (variety)
