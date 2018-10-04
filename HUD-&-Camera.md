* [TitleScreen Menu](https://github.com/BlackHoleGames/Blackhole/wiki/HUD-&-Camera#title-screen-menu)
* [In-Game Cameras](https://github.com/BlackHoleGames/Blackhole/wiki/HUD-&-Camera#ingame-cameras)
* [Pause Tutorials](https://github.com/BlackHoleGames/Blackhole/wiki/HUD-&-Camera#pause-tutorials)



***

### Title Screen Menu
* Ref: [Gradius (NES)](https://www.youtube.com/watch?v=xKnT_XQsFyU)
* Spacecraft image is cursor
* When **PLAY** button is pressed the word flickers
* When **QUIT** button is pressed the player has to confirm (Yes or No)

Sample:

![](https://image.ibb.co/nzMn2z/Positions_Sample.png)

**Fonts:** 
* Title Screen Menu: [Airstrike by Iconian Fonts](https://www.1001freefonts.com/airstrike.font)
* In-Game: [Ferret Face by Iconian Fonts](https://www.1001freefonts.com/ferret-face.font)

### HUD Elements:
* Lifes & Shields
* TimeBomb 
* GTL multiplier
* Score Points

![](https://preview.ibb.co/hNMbMp/HUDv2.png)

***

### In-Game Cameras
* There is a Camera Shake when player is hit
* When changing from Normal to Time Warp or around, the player **must be set to the same YZ_axis coords** (to avoid camera-changing bugs because player can NOT move on the Y_axis when is TimeWarp and viceversa

**Camera 1: Normal**
* Aerial view with perspective

![](https://image.ibb.co/hpjkU8/Camera2.jpg)

**Camera 2: Time Warp**
* Third person view from back with perspective

![](https://image.ibb.co/dWeVwo/Camera3.jpg)

**Post-Processing Profiles:**

* Normal (clean)
* Black Hole (noise and distorted)

***

### Pause Tutorials

When the player has to learn a skill, the game is paused and a message appears explaining how to use that skill


Main Weapon (blue laser) and TimeBomb are disabled when the game starts

**Laser use**

* The game is paused when the first enemy appears
* Screen Message: Press RT or LeftClick to fire
* 1 sec delay
* Only RT or LeftClick unpause the game
* Main weapon enabled

**TimeBomb use**

* Second enemy (armored) hit points set to 50000 
* The game is paused when fires the last of 5 bullets
* Screen Message: Press A or SpaceBar to Slow Time
* TimeBomb UI icon blinks
* 1 sec delay
* Only A or SpaceBar unpause the game
* Enemy (armored) hit points set to 1 
* TimeBomb
* TimeBomb is in Cooldown
* TimeBomb enabled 

**TimeBomb during TimeWarp use**

* When the Bus is on first plane the game is paused
* Screen Message: Press A or SpaceBar to dodge easier
* TimeBomb UI icon blinks
* 1 sec delay
* Only A or SpaceBar unpause the game
* TimeBomb
* TimeBomb is in Cooldown


