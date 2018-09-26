### Title Screen Menu
* Ref: [Gradius (NES)](https://www.youtube.com/watch?v=xKnT_XQsFyU)
* Spacecraft image is cursor
* When PLAY button is pressed the word flickers
* When QUIT button is pressed the player has to confirm (Yes or No)

Sample:

![](https://image.ibb.co/nzMn2z/Positions_Sample.png)

### Fonts: 
* Title Screen Menu: [Airstrike by Iconian Fonts](https://www.1001freefonts.com/airstrike.font)
* In-Game: [Ferret Face by Iconian Fonts](https://www.1001freefonts.com/ferret-face.font) (Checkbook by Allen R. Walden) old

### HUD Elements:
* Lifes & Shields
* TimeBomb 
* GTL multiplier
* Score Points

![](https://preview.ibb.co/hNMbMp/HUDv2.png)

***

### Camera
* There is a Camera Shake when player is hit
* When changing from Normal to Time Warp or around, the player **must be set to the same YZ_axis coords** (to avoid camera-changing bugs because player can not move on the Y_axis when is in faster(x2) or in the Z_axis when is in Fast(x1.5))

**Camera 1: Normal**
* Iclined view with perspective
* Slowly follows the player in X-axis
* The player cannot overlap the Hud elements

![](https://image.ibb.co/hpjkU8/Camera2.jpg)

**Camera 2: Time Warp**
* Third person view from back with perspective
* Slowly follows the player in X and Y-axis
* The player **can** overlap the Hud elements

![](https://image.ibb.co/dWeVwo/Camera3.jpg)

***

### Post-Processing Profiles

* Normal
* Black Hole

