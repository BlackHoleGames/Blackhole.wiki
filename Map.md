### Game
1. Outer Space
1. Inner Struct
1. Inside the Black Hole

***

* **Wave:** Number of wave
* **Time:** Seconds added from the last enemy(start in 0:00, * = wait untill last enemy dies)
* **Enter/Exit:** Enemies enter/exit the screen through these points (* = No exit) 
![](https://image.ibb.co/cBxjm8/Enemy_Comes_From.jpg)
* **Enemy:** Number and type
* **Details:** Small description
* **Presentation:** Intended skills usage

***

### Outer Space

![](https://image.ibb.co/k10bzT/00_Game_Wave1.jpg)

**Meteors:** With 1 prefab can be infinite meteors
* Spawns randomly far away in StartBox
* Modify all axis scale randomly xyz(1 to 3)
* Modify each axis scale randomly x(1 to 2), y(1 to 2), z(1 to 2)
* Modify each rotation x(0 to 359),y(0 to 359),z(0 to 359)
* Rotation speed (1 to 3)
* Travel speed (10 to 15)
* Delete when collision with EndBox


### Inner Struct

### Inside the Black Hole


### Outer space: Floating prefabs

***

### Inner Struct: Tube Sections

Sometimes in the game the player will enter in a section of the map within somekind of structure, dodging walls and more

![](https://image.ibb.co/ecjSTd/TubeMap.jpg)

**How it works:**
* The first section spawns in 0,400,0
* The sections come faster to the player over the Z-axis 
* There will be always 4 or more sections in front of the player
* When a section reaches the 0,-100,0, spawns a new section in 0,400,0 
* The sections will be deleted in 0,-200,0

![](https://image.ibb.co/dQqgMy/TubeMap2.jpg)

The tube map is composed by 4 types of sections:
* **Clean:** Just the structure
* **Wall:** Half way blocked by a wall
* **Bridge:** Small structure crosses through the middle
* **Hole:** All the section closes to a small hole

_Can be found in Assets/Map_

### Properties (Unity u):
* 100 units long in Z-axis
* Can rotate each 45 degrees in Z-axis

![](https://image.ibb.co/cpf3ZJ/TubeMapY.jpg)

**Rotation Screens:**

![](https://image.ibb.co/cM1JZJ/Tube_Map_R1.jpg)
![](https://image.ibb.co/kap5EJ/Tube_Map_R2.jpg)
![](https://image.ibb.co/iJpBod/Tube_Map_R3.jpg)
![](https://image.ibb.co/bPTFEJ/Tube_Map_R4.jpg)



**Note:** There will be more Clean sections (variety)

***

### Inside the Black Hole: Multiple visual effects
