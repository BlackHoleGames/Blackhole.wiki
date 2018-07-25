* [Game Timeline](https://github.com/BlackHoleGames/Blackhole/wiki/Timelines#game-timeline-gtl)
* [Player Timeline](https://github.com/BlackHoleGames/Blackhole/wiki/Timelines#player-timeline)
* [Alien Timeline](https://github.com/BlackHoleGames/Blackhole/wiki/Timelines#alien-timeline)

***

### Game Timeline (GTL)

This is the game speed affecting **Camera**, Waves, Enemies, Enemy Bullets, (Asteroids) 
**3 levels:** 
* Normal (x1)
* Fast (x1.5)
* Faster (x2)

**How it works?**
* While the player is not Hit the GTL increases
* If the player is Hit the GTL stops during the Danger
* If player is Hit during the Danger, Slow Motion and turns to GTL "Normal"
* It takes 6s from Normal to Fast
* It takes 8s from Fast to Faster 
* It takes 10s Time Warp to be up
* It takes 24s after Time Warp usage to be up again (this CD resets if falling to "Normal")

![](https://camo.githubusercontent.com/c92cf626aa0f19acb9f8016fc37b086c4eee3ba8/68747470733a2f2f696d6167652e6962622e636f2f64444c55304a2f78317832783378342e6a7067)

***

### Player Timeline

This is the player speed affecting player's ship movement speed and player's weapon speed
* Always runs x1
* The Player Speed can be slowed by some enemy weapons (provisional, after build, maybe boss)


***

### Alien Timeline
This is the enemy speed affecting each enemy's ship movement speed and each Enemy Bullets
* All enemies and enemy bullets are normally affected by the [GTL](https://github.com/BlackHoleGames/Blackhole/wiki/Timelines#game-timeline-gtl) (x1x2x3)
* Time Bomb slows down the enemy speed and bullets. **Explained in Time Bomb section** 
* Time Bomb does **NOT** affects waves spawning speed
