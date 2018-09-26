### Title Screen Menu
* Ref: [Gradius (NES)](https://www.youtube.com/watch?v=xKnT_XQsFyU)
* Spacecraft image is cursor
* When **PLAY** button is pressed the word flickers
* When **QUIT** button is pressed the player has to confirm (Yes or No)

Sample:

![](https://image.ibb.co/nzMn2z/Positions_Sample.png)

### Fonts: 
* Title Screen Menu: [Airstrike by Iconian Fonts](https://www.1001freefonts.com/airstrike.font)
* In-Game: [Ferret Face by Iconian Fonts](https://www.1001freefonts.com/ferret-face.font)

### HUD Elements:
* Lifes & Shields
* TimeBomb 
* GTL multiplier
* Score Points

![](https://preview.ibb.co/hNMbMp/HUDv2.png)

***

### inGame Cameras
* There is a Camera Shake when player is hit
* When changing from Normal to Time Warp or around, the player **must be set to the same YZ_axis coords** (to avoid camera-changing bugs because player can NOT move on the Y_axis when is TimeWarp and viceversa

**Camera 1: Normal**
* Aerial view with perspective

![](https://image.ibb.co/hpjkU8/Camera2.jpg)

**Camera 2: Time Warp**
* Third person view from back with perspective

![](https://image.ibb.co/dWeVwo/Camera3.jpg)

***

### Post-Processing Profiles

* Normal (clean)
* Black Hole (noise and distorted)

***

### Pause Tutorials

**1. Laser use**

    * Main Weapon (Blue Laser) disabled
    * The game is paused when the first enemy appears
    * Screen Message: Press RT or LeftClick to fire
    * 1 sec delay
    * Only RT or LeftClick unpause the game
