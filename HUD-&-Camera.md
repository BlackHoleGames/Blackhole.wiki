### Fonts: 
* Main title: [PROMETHEUS font — Created in 2011 by SpideRaYsfoNtS](http://www.fontspace.com/spideraysfonts/prometheus)

### HUD Elements:
* Score Points
* Time Bomb CD
* Shield Bar
* Map Timeline
* GTL multiplier

![](https://image.ibb.co/hTegs8/HUD.jpg)

***

### Camera
3 States: Normal (x1), Fast (x1.5) and Faster (x2)
* There is a Camera Shake when player is hit
* When changing from Fast(x1.5) to Faster(x2) or around, the player **must be set to the same YZ_axis coords** (to avoid camera-changing bugs because player can not move on the Y_axis when is in faster(x2) or in the Z_axis when is in Fast(x1.5))

**Camera 1: Normal (x1)**
* Top view with perspective
* Slowly follows the player in X-axis
* The player cannot overlap the Hud elements

![](https://image.ibb.co/iOCZC8/Camera.jpg)

**Camera 2: Fast (x1.5)**
* Iclined view with perspective
* Slowly follows the player in X-axis
* The player cannot overlap the Hud elements

![](https://image.ibb.co/hpjkU8/Camera2.jpg)

**Camera 3: Faster (x2)**
* Third person view from back with perspective
* Slowly follows the player in X and Y-axis
* The player **can** overlap the Hud elements

![](https://image.ibb.co/dWeVwo/Camera3.jpg)

