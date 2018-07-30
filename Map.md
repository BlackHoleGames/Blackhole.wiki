### Game

![](https://image.ibb.co/iAPzG8/0000Game.jpg)

**Space Skills 2D**
* Easy difficult
* Skills exposition
* Some destroyable meteors in the end

**Meteor Time Warp 3D**
* First Time Warp
* Show what's coming (Meteor storm)
* Dodging time (can destroy some meteors)

**Meteor Enemies 2D**
* Normal difficult
* Skills validation

_**Posible Radiation Storm (some enemies and mini boss)**_

**Mini Boss 2D/3D**
* 2d Combat, once Boss HP is 0, Time Warp
* Kill the mini boss in Time Warp (Time warp continues)

**Struct Time Warp 3D**
* Second Time Warp
* Show what's coming (Giant struct)
* Dodging time (CANNOT destroy anything)

**Struct Enemies 2D**
* Hard difficult
* Skills challenge

**Boss 3D/2D/3D**
* Enter the Black Hole (Time Warp)
* Phase 1 (2D)
* Phase 2 (2D/3D)
* Phase 3 (2D)

**Escape 3D**
* Time Warp to escape de Black Hole
* No dodging time, just epic



***

* **Wave:** Number of wave
* **Time:** Seconds added from the last enemy(start in 0:00, * = wait untill last enemy dies)
* **Enter/Exit:** Enemies enter/exit the screen through these points (* = No exit) 
![](https://image.ibb.co/cBxjm8/Enemy_Comes_From.jpg)
* **Enemy:** Number and type
* **Details:** Small description
* **Presentation:** Intended skills usage

***

![](https://image.ibb.co/dmf8Yo/00_Game_Waves.jpg)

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
