### Issues
* **Si mantienes un movimiento de la nave al pasar a time warp se conservan los ejes de juego de 2d** (Arreglado, comprobadlo bien) **Sigue pasando a veces, se me han cruzado los controles**
* Slow motion se activa al impactar en danger por segunda vez
* Los disparos cargados **deben** afectarse x la time bomb
* Los ghosts q no hagan sonido al disparar, si no es una locura (los ghosts no hacen sonido de disparar, no tienen audio source ni en el codigo lo hacen) **Pues se oyen el doble de disparos si mantienes el boton y aparece un ghost. Vale, es el player q dispara el doble de rapido cuando aparece un ghost xD** (entonces esta bien?)
* En principio no deberia hacer sonido impactar a un enemigo "inmune" pero lo mejor será poner 3 sonidos (hit, inmune, weak point)
* Si mantienes el disparo cada X tiempo se oyen dos disparos super fuerte (vale, son las balas enemigas, bajar mucho el sonido de las balas enemigas normales, solo el charged se debe oir claramente) Hay q usar un sonido propio para los aliens. Y creo q se oye asi de fuerte porque se solapan dos a la vez
* Entre transiciones del TimeWarp se jode la camara a veces
* El pitch de la nave mas rapido (x2) (Arreglado)
* Los enemigos q orbitan no se ven afectados por la TimeBomb (arreglado, les faltaba el tag de "Enemigo")
* Los escuadrones enemigos tienen que caber en pantalla en todas las camaras 

* El espacio en el que se mueve el jugador durante el Time Warp debería ser mucho más reducido amén de que no se salga de la pantalla (se podrían hacer públicas esas variables? Hay variables publicas que limitan el rango máximo que el jugador se puede mover en cada eje)





***

### Arreglado (Grande Max)
* Las balas que han sido ralentizadas por la timebomb ya no pueden volver a serlo (y deberian) (arreglado)
* Si estabas manteniendo el disparo al spawnear un ghost , este no dispara hasta q lo sueltas y le vuelves a dar (arreglado)
* si solo haces click en el disparo no dispara (arreglado)
* de las naves invulnerables cuando las puedes matar la ultima no hace ruido de explosion (arreglado)
* Las naves han de estar sincronizadas con el disparo del jugador (arreglado)
* Los disparos apuntados de los dos grandotes a la misma velocidad que las balas normales (Arreglado)
* Las balas alienigenas mas grandes (alrededor de un 50-75% más) (Arreglado)
* Los aliens que vuelan dando vueltas que vuelen mucho mas lentos (entre el 40-50% de lo q van ahora) (arreglado)
* Despues del primer Time Warp, los siguientes fallan y hace un salto de camara raro y vuelve a cam2 (arreglado)

* Todas las burst de balas (las q son 5 en linea recta y las apuntadas) que disparen 3 en vez de 5 que si lanzas Time Bombs se acumulan demasiado y cierran demasiados espacios (Después de esto lo mismo que ataquen mas a menudo) (Arreglado, por cierto tambien es publica la variable para el numero de disparos que hacen y la frecuencia, pos si quereis hacer pruebas y balancing)


***

### Por concretar
* Parece q tiene algo de aceleracion el player, y deberia ser velocidad constante , q para esquivar en estos juegos se necesita input input instant


***

### Various Links:

* **Time Bomb, explosions, and more:** KY Magic Effects Free
* **Diablo3 Health effect:** https://simonschreibt.de/gat/diablo-3-resource-bubbles/