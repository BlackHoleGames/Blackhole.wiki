### Issues

**Playtesting 6 Octubre:**

Se acabó!

***

### Arreglado 


* Setear los scores por defecto a 80,000 70,000 60,000 55000 y 50000 **(Hecho)**
* poner 3 segundos mas de cooldown a la TimeBomb porque ahora se recarga mientras está invulnerable (si tiene 6 que sean 9) **(Hecho)**
* Quitar todos los comandos para hacer "trampas" q teniamos para hacer playtesting (invulnerable, setear GTL pasar de pantalla y todo lo q haya) **(hecho)**
* Mirar un pequeño bug q nos maancha el proyecto porque ya casi no tenemos ni uno q es q se queda a veces alguna Timebuble flotando en medio de la pantalla porque le afecta la Timebomb para siempre y si justo entras en TimeWarp se queda ahi como un grano **(hecho)**
* Fran, la musica no encaja en los creditos posiblemente por el aspect ratio, hay q encajarla como ayer pero con la build 
**(hecho)**
* La TimeBomb entra en cooldown sin apretarle al subir una GTL, **PRIORIDAD ABSOLUTA**
* A veces tb desaparece de la UI y no la puedes usar en toda la partida (creo q es al activarse el tutorial de TimeWarp) **PRIORIDAD ABSOLUTA**
* No tienes TimeBomb preparada para usar al terminar la invulnerabilidad y deberia, antes si estaba pero ya no
* La escena final q no se pueda quitar con el Start, te la tienes q comer entera
* Si Spammeas el Start se oye sin parar **(Work In Progress)**
* Setear los scores por defecto, para entrar mínimo (por determinar)
* El cuerpo del miniBoss tiene q dar 0 pts, la cabeza del miniBoss 5000pts. El boss nave gigante al morir su ojo central de arriba 10000 y los 4 ojos (cuando mueren todos) darte 10000 pts **(hecho)**
* Desabilitar el ESC cuando estas en el pause tutorial 1, porque si no te quedas jugando con el tutorial en pantalla y sin disparar toda la partida **(hecho, testeadlo)**

* Las frases de los tutoriales deberian estar en una linea 
* Hay q colocar bien las letras de las escenas (se ha quitado opciones pero se ha dejado el hueco ahi, la historia esta muy alta, el PressTart del Briefing es muy grande) **(Hecho)** ajustar entre los dos
* Las frases del final van a mil por hora, si esta la gtlx3 aqui sique hay q setearla a x1 y q no suba.Las letras son demasiado grandes. Hay q retrasar el inicio de la cancion, alargar el fade to black al acabar de matar los 4 ojos y no quitarle los inputs al player, me he quedado inclinado sin poder hacer nada durante el fade to black, los creditos tienen q empezar cuando empiezan los tambores de la cancion, el dedicated to y los 3 abuelos no van con las letras hacia arriba , salen en el centro con un fade despues de q se hayan perdido los ultimos creditos por arriba, despues se van con un fade to black poco antes de terminar la cancion.
* Reducir un poco el radio de explosion de los 4 ojos cuando se tiran a por ti (Para q solo te den si te quedas quieto) **(hecho)**
* Que los 4 ojos no disparen a la vez, q disparen cada 4 seg con un retraso de un seg cada uno (o sea, q vaya saliendo una bala por segundo a por ti de ellos, no las 4 a la vez si no es demasiado dificil) **(hecho)**
* Mola mucho como entran los 4 ojos pero q no les puedas dar hasta q empiecen a disparan (o q no hagn ruido de impacto) **(hecho)**
* El Esc tb deberia hacer saltar de las escenas de historia y leaderboard como el PressStart **(Hecho)**
* Quitar el PressStart de la escena de GAMEOVER y bajar las letras abajo **(Hecho)**
* Despues de morir en la pantalla de records le das al start y no se cambia la escena pero se oye todas las veces q le das **(Hecho)**
* Podria afectar la GTL a los PS_TimeWarpEffect_Global y PS_TimeWarpEffect_Center? tienen simulation speed 1, y deberian ir a 1,5 y 2 con GTLx1,5 y GTLx2, Tb deberian ralentizarse si usas la TimeBomb, es importante porque es el efecto de velocidad durante los TimeWarps **(se acelera, pero no se ralentiza)**
* Los pause Tutorials son imprescindibles para q el jugador q no ha jugado nunca sepa como va el juego **(Estan hechos)**
* Si vuelves de la Pausa la GTL no sube nunca mas en toda la partida, **Parece irreproducible este error ahora - Prioridad Absoluta**
* La cabeza del miniboss se empana demasiado cuando se queda sola para dispararte, deberia hacerlo mucho antes y mas a menudo **(he hecho que dispare mas a menudo)**
* La UI está chafada, no puede ser que se vea toda la UI así (Tb esta demasiado abajo) **(Hecho)**
* El reloj de la TimeBomb cuando se recarga empieza a llenarse la circumferencia pero de repente antes de llenarse ya se pone llena de golpe y deberia hacer toda la circumferencia **(Hecho)**
* El icono de la TimeBomb no deberia estar hasta que empieza el pause tutorial de esta **(Hecho)**
* Al icono de la timebomb (clock) le falta el ciculo negro pequeño por delante cuando se recarga para q se vea como una linea curva q se va llenando **(Hecho)**
* Al entrar en el agujero negro parece q se resetea la GTL, no deberia resetearse nunca si no es por un impacto **(El stop timewarp seteaba a 1 la escala de tiempo pero no tocaba nada mas y eso jodia la gtl)**
* Ralentizar con la TimeBomb los PS de las balas enemigas (llama, bala y chispas al petar)
**(Hecho - deberia aparecer)**
* Habria q deshabilitar la pausa justo cuando pierdes la ultima vida **(hecho)**
* Al guardar mi nombre por entrar en la puntuacion, solo me ha dejado poner dos letras, ademas de q el reloj iba muy rapido **(Hecho - Problemas con restoreTimer falta saber como finalizaste el juego)**
* Durante la fase de batalla de los meteoritos me han dejado de salir enemigos y se ha quedado el juego para siempre volando ahi sin avanzar. **(Me ha pasado una sola vez, y he intentado de muchas maneras intentar reproducirlo pero lo ha hecho bien todo el rato)**
* Durante la pausa, si scrolleas al YES no se oye nada y hacia el NO si **(Hecho)**
* Si vuelves de la pausa con el boton "A" se lanza la TimeBomb sin querer siempre que la tienes UP **(Hecho)**
* Hay records muy raros por defecto (parecen los de prueba, estan todos en 200XXX) y no puedo sueprarlo y ver si funciona lo del nombre **(Debes borrar el archivo)**
* Si no tocas nada al arrancar el juego la historia pasa dos veces seguidas **(Hecho)**
* Cuando te impactan el icono de la bomba se tendria q resetear porque se está recargando y de repente la puedes usar despues de la invulnerable, es muy lioso **(Hecho)**
* Al morir la ultima tampoco deberia recargarse la TimeBomb **(Hecho)**
* Me he pasado media partida en GTLx1 no subia (especialmente durante los TimeWarps pero tampoco en la batalla) **(El restore time no estaba haciendo nada y jodía la gtl, ahora debería hacerlo bien)**
* El boss estaba seteado en la phase 4 y me han llevado directo a los 4 ojos **(Hecho)**
* La TimeBomb deberia ralentizar las estructuras del buckle de estructuras **(hecho) Por mas q lo pruebo no se ralentiza las paredes de la parte de batalla dentro de la estructura (buckle)** **(arreglado)**
* Poner AGL (primero) y JIN en las puntuaciones por defecto **(Hecho)**
* Las 2 primeras puntuaciones por defecto son mas bajas q la tercera **(Hecho)**
* El No para volver al juego desde la pausa deberia poderse apretar con el Esc, el Start(Pad), Intro y A(Pad)
**(Hecho - Hay un problema con parar y salir pulsando el A: Activa automaticamente la timeBomb)**
* Los 4 ojos ultimos no da puntos **(hecho)**
* Al matar los 4 ojos no empieza la escena final **(hecho)**
* Al matarme la escena de Game Over no se ve, se queda en negro para siempre **(Hecho)**
* La pausa inGame deberia hacerse con el EsC o el Start del Pad y deberia preguntar: Exit game? y estar el scroll encima del NO por si solo esta haciendo una pausa no vaya a salir sin querer **(Hecho)**
* Cuando vuelves de la pausa muchas veces pasa que no puedes moverte nunca mas ni disparar (me ha saltado una alerta de missing gameobject QuitConfirm)**(Hecho)**
* Quitar las opciones del titulo **(Hecho)**
* La musica se para cuando entran los leader boards **(Hecho)**
* Entering the BlackHole con fuente antigua, deberia ser la nueva **(Hecho)**
* No conserva las GTL cuando va pasando por TimeWarps, y a veces no suben, y a veces tienes 2 ghost y esta en x1, se ve cuando matas al miniboss y entras en timewarp estructura va a x1 aunq ponga x2 y lleves 2 ghost. Tb he observado q me han matado estando en x1,5 y al renacer tenia un ghost y x2 y ya no me salian mas ghost porque no habia mas niveles de GTL. Yb estoy jugando ahora sin ghost pone x1 pero estoy a velocidad x2 realmente y asi se queda **(Creo que esta arreglado, testead)**
* El confirm del pause actua rarisimo, a veces no te deja mover el scroll, me ha sacado del juego con el si y con el no, y me deja moverme y jugar mientras hace fade to black (deberia salir directo si aceptas nada de fade to black ni seguir jugando) **(Hecho - Sale del juego y vuelve a history)**
* Despues de la invulnerable darle al jugador la TimeBomb lista para usar **(Hecho - Que hacemos en caso de que este medio recargando la bomba? Ahora mismo salta a 100% de golpe)** tiene q poder volverla a usar, asi q si ya se resetea del todo bien esta
* Los 4 eyes se tiran de culo cuando se quieren suicidar y se deberian tirar mirando al player y seguir rotando **(se tiran ahora de cara al player y rotan pero no se aprecia por lo rapido que van)**
* Escena final (mensaje y creditos) **(Work In Progress) **(Hecho)**
* Quitamos la escena de video y asi nos ahorramos mucho peso de video y grabarlo (no voy a actualizar el circuito del gdd), pero quedara asi: logo, historia, title, records, title, historia, title, records... **(Hecho)**
* Implementar la version final del ojo de los 4 eyes ubicado en /Prefabs/The4Eyes/The4Eye_Finalv1 **(hecho)**
* En la pantalla de Play Game el titulo esta demasiado arriba **(Hecho)**
* Si dejas pasar la historia luego cuando sale la tierra no sale el titulo: Black Hocalypse y no circuita con leaderboards, tampoco si estas en play game y no le das a nada durante 15s vuelve al circuito **(Hecho)**
* Se puede tirar una TimeBomb al empezar a jugar mientras aun se esta recargando la TimeBomb y no deberia, pero no toqueis esto q cuando la desactivemos para el pause tutorial seguramente se arregle, pero q conste
* Quitar q se muestre el press start durante la historia (pero q si se le pueda dar), y bajar el texto de la historia abajo. **(Hecho)**
* Inactividad en el menu seleccionable **(Hecho)**
* Añadida la alarma en BH **(Hecho)**
* La iluminacion de la tierra en las escenas ha variado y faltan luces (lo mismo estan desactivadas) **(hecho)**
* Escribir en pantalla: Entering the Black Hole **(Hecho) - Me falta saber hasta cuando debe aparecer este mensaje (deberia salir un poco antes, 2s, y parpadear 3 veces)****(Work In Progress)**
* El fade to black no encaja en mi pantalla, no lo tapa todo me quedan 2 margenes visibles **(Need to review)**
* El reverb zone, lo usaremos a partir de ahora asi: El Reverb Zone (Normal) estará siempre activo, Si usamos TimeBomb se cambiará por Reverb Zone (TimeBomb), y dentro del agujero negro en vez del normal usaremos Reverb Zone (BlackHole) **(hecho, pero comprobadlo)**
* En vez subir y bajar valores de volumen de la musica con la TimeBomb, podrias setearlos asi a lo mejor no pasa o si pasa no se notará **(hecho, creo)**
* Los meteoritos te matan de 1 hostia (seguramente por ahcer q el boss te mate de 1 hostia) y deberian hacer daño "normal" **(arreglado)**
* El cambio de camara durante el "Entering the Black Hole" no deberia verse, deberia ocurrir mientras esta la pantalla en negro **(Hecho)**
* La GTL no vuelve bien, me han matado y pone x1 pero esta en x2 y no me salen fantasmas ni avanza la GTL **(arreglado)**
* La GTL salta directamente al ultimo estado y solo te da un fantasma, deberia pasar por los 3 estados e ir dando 1 y luego 2 fantasmas **(arreglado)**
* La "intro" (historia en 3 partes) deberia tener la fuente mas pequeña (la mitad) y centrada en la parte de abajo, deberia caber toda la frase en una linea si es posible. Los tiempos son demasiado cortos, no da tiempo a leer, doblarlos y la transicion (fade to black) mas suave, el doble de larga tb. Tb deberia tener la musica del titulo **(Hecho)**
* El ojo del boss de la cabeza no se pone rojo al impactarle **(hecho)**
* Desactivar los colliders del Boss_Head mientras esta entrando en pantalla, q me ha matado al pasar para arriba antes de luchar **(hecho)**
* Nuevo [HUD](https://github.com/BlackHoleGames/Blackhole/wiki/HUD-&-Camera#hud-elements) simplificado (hacerlo juntos)
    * Al subir la GTL se deberia apagar el actual y el siguiente parpadea 4 veces en 2s (encendido,apagado,encendido,apagado)  para quedarse encendido despues (este proceso se debe interrumpir si el jugador recibe un impacto)**(Hecho) (parpadea permanentemente y solo deberia hacerlo al entrar en un nuevo estado)(q parpadee mas rapido, lo mismo en 1s)** **(Hecho)**
* Usar la fuente Airstrike para las letras de las escenas **(Hecho)**
* Cuando te dan la primera vez se deberia cambiar el icono de vida(UI) con escudo por uno sin escudo **(Hecho)**
* **Te tienen que dar 3 veces para matarte cuando tendrian que ser 2** **(Hecho)**
* Ya no hay UI roja, fuera toda **(Hecho)**
* El boss deberia ralentizarse (su movimiento) con el uso de las TimeBombs para esquivar mejor los reactores **(hecho)** no puedo comprobarlo hasta q se arregle el salto de los reactores
* Se salta la fase de los reactores del Boss sin jugarla **(hecho)**
* Hacer nuevos the 4 eyes **(hecho)**
* Al explotar el player (fragmentacion) los Ghost desaparecen de golpe y deberian desaparecer con su PS de morir **(hecho)**
* Solo tendras una TimeBomb con Cooldown (fuera cargas) Cooldown por determinar poner a 6s mientras **(Hecho)**
* El collider del charged shot (al menos el del boss final) tiene q desaparecer un poco antes porque te mata cuando ya no hay rayo (porque aun hay particulas fuera de pantalla volando) tengo una idea para hacer entre los dos **(he ajustado un poco para que el laser quite el collider un poco antes, justo cuando no hay rayo)**
* New HowToPlay image **(Hecho)**
* Todos los ojos de los 4 ojos se guardan la misma posicion, deberian guardar la q les tocaria segun el delay al lanzarse **(hecho)**
* Chocar con el boss deberia matarte directo (ya he puesto todos sus colliders, estan dentro del boss) **(hecho)**
* Las balas q dispara el miniboss (body) viajan superlentas , apenas se mueven un metro en toda su vida **(Hecho)**
* YA NO HAY SLOWMO, lo cambiamos por una TimeBomb de emergencia, q se dispara sola y le pisa el CD a la del jugador, Si mueres (fragmentacion) no salta la TimeBomb de emergencia **(Puesta la timebomb de emergencia)**
* La musica cuando se entra en el agujero negro q se baje poco a poco no q se pare de golpe (de 100% a 0% en 2seg) **(arreglado)**
* Al boss final cuando disparas por su "cuerpo" o a los reactores ya muertos las balas deberian impactar (y salir las chispas) aunque no hagan daño, lo mismo con los meteoritos (durante el 1er TimeWarp las balas traspasan los meteortitos y deberian impactar) (nota: impactar algo a lo q no haces daño no deberia hacer sonido, solo las chispas)**(Hecho, buen trabajo Esteban, q guapo eres)**
* Mas intenso el aviso del chargedshot **(hecho)**
* La GTL actual tiene el icono "encendido" **(Hecho)**
* Los 4 ojos no se tiran a por ti, se tiran al centro de la pantalla, si te apartas de ahi pasan de largo sin peligro alguno, deberian guardar la posicion del jugador justo antes de tirarse cada uno y obligarle a moverse **(hecho) Esto no funciona como se esperaba, si explotan hay q ponerles una collider de esfera del tamaño de la explosion porque si no es imposible q den al player** **(añadido el collider a la explosion)**
* El fade to black del agujero negro tiene q ser desde q empieza al sonido hasta 2s antes de cambiar de camara que se quedará la pantalla en negro, y 1 segundos despues un fade from Black de 3s (no tiene q ser exacto) **(Hecho) Ya está casi pero cuando vuelve la imagen la camara sale super cerca y no se puede jugar** **(arreglado)**
* Audio Reverb Zone, he añadido una zona de reverb que hay q activar cuando se usa la TimeBomb pero no se que pasa que no está afectando al sonido, le podeis echar un un ojo: [https://www.youtube.com/watch?v=tH2TyS-_okE] https://www.youtube.com/watch?v=tH2TyS-_okE) **(arreglado) si? yo no oigo ninguna diferencia** **(esta puesto, funciona y lo comprobé, la timebomb dura tan poco que no se aprecia)**
* Espaciar los momentos, hasta q no hayan enemigos no entrar en TimeWarp y destruir todas las balas enemigas que aun vuelen (destruir significa hacer explotar con su sistema de chispas) **(Añadido un espaciado, es publica y se borran los proyectiles, instancio los PS_hit ahora)**
* Si es la ultima vida no te deberias recomponer **(Hecho)**
* 2s despues de explotar el player en la ultima vida fade to black de 100% a 0% en 2s (4s total) **(Hecho)**
* Camera shacke y vibracion del mando durante todo el sonido entrando en el agujero negro hasta q cambia de camara (q estara toda la pantalla negra) **(Hecho)**
* Ocultar el cursor durante todo el juego **(Hecho)**
* Menos Lava Tierra **(hecho)**
* Nuevo sistema de vida: (esto esta hecho no?)
    * No se usará barra de escudos
    * Simplemente tendras dos "toques"
    * Cuando el jugador recibe el primer impacto: Slowmo y pierde el escudo (cambiamos el icono de la Ui)
    * Cuando el jugador recibe un segundo impacto sin tener escudo muere (los rayos te matan directo)
    * No hay ninguna forma de recuperar el escudo
* Hacer nueva UI de las TimeBombs (hecho)
* Que la TimeBomb no ralentice todo (efectos de particulas de meteoritos, la tierra, etc) nos está cascando el efecto. Me gustaría probar de ralentizar con la TimeBomb exactamente igual que si fuera un SlowMotion. **(puesto el slomo para que comprobeis si es lo que se busca, el player no esta acelerado)**
* Hay impactos q no te hacen daño, se ve con las 2 primeras naves enemigas (pasa a lo largo de todo el juego, cuesta ver por q las balas van de 3 en 3 y te da la 2a) **(creo que esta arreglado, comprobadlo)**
* Alejar un 50% mas el agujero negro (Que lo he hecho el doble de grande) **(hecho)**
* Falta el camera shacking y todo el feedback del PS_Alert cuando te chocas durante los TimeWarps **(hecho)**
* Mas intenso el vuelo del TimeWarp (las estrellas q vienen a pantalla) **(hecho)**
* Hacer notar porque salen los fantasmas **(hecho)**
* Ajustar la regeneracion de los puntos debiles del boss **(hecho, esta cambiado mirad que tal)**
* Al impactar a los 4 ojos tiene q sonar sonido de impacto **(hecho)**
* Se le puede pegar al ojo del boss cuando está entrando en pantalla (o al menos hace ruido de impacto) y no deberia **(arreglado)**
* Los restos de destruir los Aliens q se eliminen mucho mas rapido **(hecho, está a 1 segundo)**
* No salen Ecos durante el timewarp del miniboss **(estaba montado para que no se incrementara la gtl en timewarp, ahora lo he cambiado para que lo haga incluso cuando estas en timewarp)**
* Los kamikazes se tienen q poner rojos al impactarles **(hecho)**
* Poder darle siempre a los reactores **(hecho)**
* Cambiarle el Material a OFF a los reactores despues de morir **(hecho)**
* Cambiar el color de lasTimeBubbles **(hecho)**
* Las TimeBubbles solo dan puntos **(hecho)**
* No salir por detras los enemigos **(hecho)**
* Que aumente la velocidad del juego (GTL) deberia tener un sonido q no esta implementado y ya esta el la libreria (Player_FX_LevelUp) **(hecho)**
* El boss no se mueve durante la fase de la cabeza y deberia moverse ligeramente hacia los lados y alante y atrás **(hecho)**
* El ojo de la fase de cabeza del boss deberia hacer ruido al darle (Hit) Y explotar al morir, (explosion gorda) **(hecho)**
* El ojo de la fase de cabeza del boss deberia disparar mas a menudo (casi el doble) **(hecho)**
* El ojo de la fase de cabeza del boss deberia disparar durante la fase de los weak spots (pero tarda el doble que en la fase de estar solo despues de haber subido la velocidad en el punto anterior) **(hecho)**
* No se deberia poder disparar a los puntos debiles de la cabeza del boss hasta q los cañones empiezan a disparar **(hecho)**
* No se oye sonido de impacto al darle a los puntos debiles de la fase de cabeza del boss y deberia **(hecho)**
* Los reactores del boss al morir deberian hacer sonido de explosion gorda (apenas se oye) **(he cambiado las explosiones por las explosiones gordas, ahora debería sonar más fuerte)**
* Que el Boss se mueva la mitad de rapido para llegar desde que sale hasta la fase de los reactores (para verlo bien antes de pegarte con el) **(hecho)**
* El jugador no sube GTL o no gana Ghosts durante el TimeWarp del MiniBoss **(issue repetida, esta arreglada)**
* Echar algo mas para atrás el miniBoss **(hecho)**
* Al explotar el player en la ultima vida bajar la música de 100% a 0% en 1s **(hecho)**
* TimeBombs mas intensas (no encuentro el acceso a la velocidad a la q baja el juego y cuando cambia la duracion del script de la sphere no pasa nada, revisar) **(los parametros estan dentro del script, ahora los he hecho públicos para que puedas poner los que quieras)**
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
* El pitch de la nave mas rapido (x2) (Arreglado)
* Los enemigos q orbitan no se ven afectados por la TimeBomb (arreglado, les faltaba el tag de "Enemigo")

* **Si mantienes un movimiento de la nave al pasar a time warp se conservan los ejes de juego de 2d** (Arreglado, comprobadlo bien) **Sigue pasando a veces, se me han cruzado los controles**
* El player dispara el doble cuando tiene ghosts (arreglado)
* El espacio en el que se mueve el jugador durante el Time Warp debería ser mucho más reducido amén de que no se salga de la pantalla (se podrían hacer públicas esas variables? Hay variables publicas que limitan el rango máximo que el jugador se puede mover en cada eje) arreglado
* Slow motion se activa al impactar en danger por segunda vez (arreglado)
* Los disparos cargados **deben** afectarse x la time bomb (arreglado)
* Enemigo q recibe un impacto (y lo daña) y se pone material rojo, que dure un poco mas, el doble o el triple que casi no se percibe (arreglado, ahora va con una variable por si quieres ajustar el tiempo que dura el material de "hit")
* Las Time Bubbles que se muevan mas despacio, 1/2 o incluso menos (podrian ser ralentizables por las Time Bomb?) (arreglado)
* Todos los destruibles rotan random antes de explotar en Z de 0 a 360 (variedad) (hecho)
* La luz roja de ChargedShot creceen intensity de 0 a 30 del segundo 0 al 2, luego salta a 60 y se queda ahi del 2 al 4, luego salta a 30 y baja hasta 0 de 4 a 4,5 (hecho, revisadlo porfa)
* TimeBomb final acabada, esta en prefabs/TimeBomb (Cambiar por la anterior) (hecho)
* New TimeBubble added (prefabs/Timebubble): Al tocarla el jugador se destruye la regular y se activa la TimeBubbleCatched, destruir todo el prefab 1s despues (q le de tiempo a explotar a la burbuja) (hecho, se destruye cuando se termina de explotar la burbuja, que el sistema de particulas te avisa de cuando termina)
* El ChargedShot no deberia disparar (ni empezar a disparar) hasta q los aliens esten parados en pantalla (hecho)
* Las explosiones de los trozos de alien muerto escaladas a 0,5 (El ojo no) (hecho, a revisar)
* Ya hay bala enemiga final, sustituirla por la vieja (prefabs/EnemyProjectiles/EnemyBasicProjectile New)(hecho)
* Cambiar el prefab de explosion de enemigos por el nuevo rojo (hecho)
* Ya hay Sistema de particulas para cuando las balas del player impactan (ParticleSystems/PS_ProjectileHit) (añadido)
* Añadir oleada de kamikazes **(hecho)**
* Necesitamos una nueva explosión para los proyectiles que van orientados para que no se note tanto que desaparecen de sopetón, por ahora tienen la explosión de los enemigos pero las partículas de humo son enormes aun escalando la explosión. **(he puesto el sistema de partículas de hit)**
* En los reactores la explosion aparece dos veces cuando la GTL > 1 **(arreglado)**
* si buscas un poco hay colliders invisibles en medio de la pantalla durante el time warp q paran las balas **(he encontrado en el miniboss un collider por ahi que daba por saco, pero es el único)**
* si estas muerto (a trozos) al final del meteor time warp no activas el StageFinisher **(he cambiado los stage finisher, van por posicion y no por colision, ahora es mas fácil y seguro que terminan este como este el jugador)**
* Tb me ha pasado el anterior durante el miniboss y la estructura nunca ha venido hacia mi
* Cuando los reactores del boss reciben impactos del jugador se tienen q poner en todo rojo como las naves **(arreglado)**
* Nuevo prefab del proyectil enemigo con FX de impacto (PS_EnemyBasicProjectileHit) desactivado. Borrar el "regular" al impactar y activar PS_EnemyBasicProjectileHit, borrar despues de 0,5s todo el obj **(hecho)**
* El laser del boss no se destruye cuando se muere el boss **(arreglado)**
* Las balas enemigas se crean demasiado lejos del ojo **(creo que arreglado al poner el sistema de partículas)**
* Nueva particula para los disparos de los aliens, cada vez q dispara hay q crear una en el punto 0,0,0 del alien (Particle systems/PS_EnemyShoot) //Must scale for bigger enemies
* La TimeBomb se dispara dos veces (la q toca y otra mas donde la hiciste un seg mas tarde) **(Creo que lo he arreglado, el timer de la timebomb iba con el delta time sin escalar, asi que cuando el juego va a x1.5 o x2 al sistema de partículas se reproducía el doble de rápido y le daba tiempo a dispararse otra vez y por eso salían dos)**
* Nuevo fondo de estellas (ParticleSystems/PS_TimeWarpBackground), activar en TimeWarp, desactivar 1s despues de TimeWarp (se desactiva 1 segundo despues de que el timewarp haya empezado? o 1 segundo despues que el timewarp ha terminado? **Esta hecho para desaparecer 1 segundo despues de que empieze el timewarp(más el tiempo en el que gira la camara sino se desactiva y no ves nada) pero no se ve nada)** **(arreglado)**
* Nuevo Boss añadido (prefabs/BossNew/Boss_Full)
* **BOSS:**
     * xyz(0/3.7/16.87) Posicion inicial fase reactores (y max en z)
     * xyz(0/3.7/11.15) Posicion min Z   fase reactores  
     * xyz(-4.76/3.7/16.87) Posicion max izq fase reactores 
     * xyz(4.76/3.7/16.87) Posicion max der fase reactores 
     * xyz(0/-0.9/16.87) Posicion intermedia 1 de fase reactores a cabeza
     * xyz(0/-0.9/-3) Posicion intermedia 2 de fase reactores a cabeza
     * xyz(0/-1.04/-28.93) Posicion inicial fase cabeza (y max en z)
     * xyz(0/-1.04/-32.29) Posicion min Z   fase cabeza
     * xyz(-3.25/-1.04/-28.93) Posicion max izq fase cabeza
     * xyz(3.25/-1.04/-28.93) Posicion max der fase cabeza
* Al explotar los reactores se borra el "regular" y se activa el _D (con rotacion 0-360 random para variedad en Z) **(arreglado)**
* Los weakpoints, en vez de hundirse, cuando se les quita la vida, se le pone material_OFF, si pasados 6 seg no estan los dos weakpoints muertos, empieza a parpadear (se pone en mat_Flick), si pasado 4 seg mas no estan los dos muertos, vuelve a mat_ON y hay q volverlo a matar **(cambiado, arreglado el flicker de los weakpoints y el parpadeo antes de volver a la vida)**
* Las balas de los cañones mas lentas pero más a menudo, y q no disparen todos a la vez **(hecho)**
* El ojo del boss mira al player y dispara charged shot **(escalado en 2)** **(hecho)**
* Los snipers no dejan restos ni burbujas y deberian **(hecho)**
* Al explotar los ojos de los restos de alien sale la explosion desplazada, antes no pasaba **(arreglado, la posicion del prefab explosion red estaba desplazada ahora esta en el 0,0,0)**
* Al empezar en partes adelantadas en el manager, se deberian destruir los Los meteorStorm en parte porque si no se queda ahi forever **(arreglado)**
* Poner una primera parte con algunos enemigos en el espacio antes del la tormenta de meteoros **(hecho)**
* La estructura gigante tiene q aparecer justo cuando "muere" el cuerpo del miniboss para q al entrar en TimeWarp ya esté ahí. (La estructura no se mueve hasta q muere el miniboss) **(hecho)**
* El ojo del miniboss q dispare el ChargedShot cada 4-6s (random) **(hecho)**
* En el Boss cuando metes las capsulas verdes en la fase 2, una vez metidas q no vuelvan a salir (y no salen, puedes ver que se vuelven purpura y ya no se mueven si las derrotas) **Yo no se si se vuelven purpura porque se quedan dentro, pero me vuelven a salir y no puedo pasar de esa fase** **(Ok ya se porque, modifique las capsulas del boss en la escena de test no aquí)**
* Activar TimeWarpEffect durante los TimeWarps (hecho) **A mi no me sale en ninguno de los dos** **(arreglado, antes estaba puesto el efecto, no se si se ha sobreescrito algo, pero ya esta de vuelta)**
* El alienSniper no se debe ir sin disparar dos veces y no se debe ir a medio disparo **(done)**
* Las AlienSniperWings (orejitas) del AlienSniper se escalan de 0,5 a 1 al iniciar ChargedShot, Se escalan a 0,5 en 0,5s al terminar el ChargedShot (segundo 4) **Las orejitas tb deberian salir de golpe al iniciarse la secuencia de disparo**  *<- no entiendo, las orejas salen* **Las orejillas del AlienSniper deberian salir de golpe, en medio segundo y esconderse igual, justo al empezar a cargar y justo despues de acabar el rayo** **(ok, pensaba que salian durante los 2 segundos de charge, ya esta cambiado)**
* Al terminar Meteor TimeWarp (con delay de 0,2s) Activar 2d MeteorStorm (hecho) **Q sea 0,5s q se nos ve el truco** **(Cambiado a 0,5)**
* Al entrar en TimeWarp miniboss (con delay de 0,2s) Borrar 2d MeteorStorm y crear EndMeteorStorm (hecho) **Q sea 0,5s q se nos ve el truco** **(Cambiado a 0,5)**
* q los trozos exploten en un tiempo random entre 1-2 seg (El ojo sin random) **(hecho, revisad si se ajusta a lo que buscais)**
* Ya hay FX para el impacto de las balas del player (ParticleSystems/PS_ProjectileHit). Only needs position (xyz). Can be deleted in 0.2s (hecho) **se podria acercar la posicion en el eje q va hacia el jugador un poco (media unidad) es q en TimeWarp al disparar a los meteoritos a veces se queda el efecto dentro y no se ve (solo en timewarp)**
* Escalar las explosiones enemigas (Miniboss x2, Armored x1, peques y ojos x0,5, trozos, x0,25) **(hecho)**
* Francesc, como ves poner UI shacking¿? **(Esta resuelto he incrementado el rango de movimiento hecho)**
* Quitar el humo de las explosiones **(hecho, los dos)**
* Se arregla el shake durante stage enemies **(hecho francesc)**
* Añadir tiempo de invulnerabilidad cuando el jugador "vuelve a la vida", ya que como no te puedes mover cualquier enemigo que dispare un proyectil dirigido a ti te va a volver a matar. **(hecho francesc añadimos más tiempo de invulnerabilidad)**
* Nuevo TimeGhost (prefabs/TimeGhost/TimeGhostFull):
    * Cambiar el viejo por el nuevo **(hecho francesc)**
    * Tiene su propio efecto de disparo (clonado del player). Q se active cuando dispara **(hecho francesc)**
    * Ajustar de donde sale el disparo como con el player, desde el origen del sistema de particulas de Shoot ** (En revisión Francesc)**
    * Tiene version destruible: Cuando se tienen q eliminar en vez de eso se desactiva el "regular" y se activa el _D, 1s despues se borra todo **(hecho francesc)**
    * La rotación de los enemigos se debe ajustar por código. El startRotation o derivados del multiplier incrementa la angularidad impidiendo un control exacto de la rotación **(En revisión francesc)**
* Recarga de las x3 timebombs **(hecho francesc)**
    -Aparición nuevas timebombs en función de la zona: Después del Meteor//Aparición del miniboss **(hecho francesc)**
* UI: 
    -Modificación de la barra energía **(hecho francesc)**
    -Contador de vidas **(hecho francesc)**
* Nueva Nave player añadida:
    * Con nuevos colliders (En el parent) optimizado **(2 cajas)**
    * con version destruible (Player_Spacecraft_D) **(Arreglado Francesc - Box Collider deshabilitado no responde a la necesidad -> Se propone volver con un meshCollider)**
    * Justo al activar la version destruible eliminar el objeto Impulso (es una esfera invisible para hacer q los trozos se muevan bien) **(Hecho Francesc)**
    * Con llama de disparo (PS_PlayerShoot) activarla al disparar **(Hecho Francesc)**
    * Al tirar una bomba durante 0,2s cambiar el material del Player_Spacecraft/TimeBombs por el OFF y despues volverlo al ON **(Hecho Francesc)**
    * Al tirar una bomba durante 0,2s cambiar el material del Player_Spacecraft/TimeBombsPanel por el ON y despues volverlo al OFF **(Hecho Francesc)**
* Nueva escena para pantalla de titulo
    * hay q hacer rotar el objeto EarthPivot en el eje local de la Y (muy despacio) **(Hecho Francesc)**
    * Añadimos nuevas screens del planet cuando va navegando por el mapa **(Hecho Francesc)**
* Si el jugador recibe el segundo impacto durante el alert mode y no tiene suficiente vida para sobrevivir no se entra en slow motion y el jugador explota **(Hecho Francesc)**
* La primera mitad del tiempo de los trozos es con el material flick, la segunda es con el Off (se quedan sin luz)**(hecho Francesc)**
* q el material flick vibre el doble de rapido (hecho) **Se quedan encendidos al final, el ultimo material tiene q ser el OFF para q parezca q se han quedado sin energia y ahora mismo se queda el On** **(hecho Francesc)**
* Todos los trozos (no solo el ojo) tienen q vibrar (material flick) y luego apagarse (OFF)**(hecho Francesc)**
* Nuevo Sistema de particulas para estado de Alerta, dura 3s como el estado, solo hay q activarlo cuando te pegan (o borrarlo si explota el player), esta dentro del manager, se llama PS_Alert **(hecho francesc)**
* El AlienSniper tenga la vida de un armored **(hecho francesc)**
* El Juego empieza con la camara cenital, borradla. No la usaremos nunca **(hecho)**
* Que al dejar de sacar fuego los reactores del boss no les puedas dar, (solo al encenderse o durante) **(hecho)**
* El ojo del boss q no te siga de primeras hasta q empiece la fase de los reactores **(hecho)**
* Poner la BlueExplosion al player (y quitar el humo) **(Hecho) No esta hecho, no está puesta la explosion azul** **Se había eliminado la linea que lo instanciaba cuando recuperamos el proyecto, ahora vuelve a estar**
* La fragmentacion del player deberia ser un poco mas rapida, (x2) y la recomposicion bastante mas rapida, (x3), te esperas demasiado si lo sumas a la invulnerable **Nos hemos pasado, hay q bajarla un poco (x1,5 y x2)** **(Hecho)**
* Hay disparos q impactan al player y no le hacen nada, el primero de la primera nave siempre es ignorado
* Muchas veces dan al player y no salen los sistemas de particulas q indican dañado, el fuego azul y la llama azul (PS_Alert). A veces tampoco parpadea.
* A veces chocas con los meteoritos, no salen los sistemas de fuego azul y no se ralentiza el juego (ahora siempre q recibes un golpe entras en slowmo), tb suena la sirena de alerta (y no hay estado de alerta ya)
* Nuevo agujero negro
    * Despues de matar los enemigos, TimeWarp hacia el agujero negro (Al activar el TimeWarp activar el prefab)
    * Al chocar con el, Fade to black(con el sonido de blackhole y durante ese sonido bajamos hasta cero la musica)
    * Unos segundos (var publica) de pantalla en negro y el juego reaparece (fade to black) en la oscuridad total,**(Hecho a la espera de si es el punto exacto)** en camara de batalla (No Time Warp), con los filtros de distorsion de la imagen 
* El mini-boss que tenga ya una cantidad considerable de vida, y al morir la parte de abajo q explote la parte de abajo y que solo la cabeza para el timewarp y q tb tenga una vida considerable y veamos como nos dispara un par de veces **(esta hecho)** Si llegas con 3 Ghost te dura nada y menos, mas vida xD
    * Darle 3 segundos invulnerable al player al empezar el juego (con parpadeo) simplemente para mostrarselo **(Hecho)parpadea demasiado rapido, asi a ojo 3 invisibles y 3 visibles por segundo**
    * Fuera el estado de alerta, lo quitamos. Volvemos a si le dan al jugador slowmotion, pero hay q subir la GTL cada 5s, y   q tenga una invulnerable de 3s cuando se acabe el slowmo (q le traviesen las balas y parpadee) **(Hecho)**
    * Falta una invulnerable para el player de 3 segundos despues de reconstruirse durante los cuales parpadee (o sea, se desactiva y activa su render) y q no colisione con nada durante, (flickea unas 5 veces por segundo) **(Hecho - Notas)** 
**- La variable GTL (pública en CamSwitchable Player -> TimeManager -> "TimeToGTLIncrease" mira de hacer pruebas antes testeando para evitar modificar la escena continuamente)**
**- Hay dos BoxColliders en CamSwitchablePlayer se deshabilitan los dos durante el proceso invulnerable**
* Script needed- He creado un empty q se llama Struct Lights, y lo he colocado mas o menos donde toca, es para que al pasar por ahi el player (no le he puesto collider) se elimine el space light (q contiene las luces normales del juego) y se active el struct light (q contiene las luces para dentro de la estructura)
* Max, no se como se instancian los tramos de estructura interna q bucklean pero hay q quitarles el cast shadows, he intentado romper el prefab pero se sigue viendo la sombra alreves del techo
* Los ghost disparan la mitad de veces que el jugador
* Volver a hacer un prefab nuevo de la tierra
* Las TimeBomb se tienen q recargar de forma independiente no una y despues otra **(Hecho)**
* A veces te dan y no pasa nada (sobretodo el primer tiro al empezar)
* Los 4 Ojos (Prefabs/The4Eyes/The4Eyes):
   * Necesito un script pequeño q haga rotal el ojo (de los 4 ojos del final) en el eje Z negativamente (velocidad publica)
   * Estos iran alreves cuando les pegas, ellos estan siempre en mat_ON y si les das se ponen un instante en mat_OFF, y cuando ya estan vencidos se quedan en OFF, cuando se vayan de la pantalla se tienen q encarar instant en la direccion q se van y volverse a iluminar con el mat_ON
* El camera shacking tiene q volver cuando le pegan al jugador, pero tiene q ser muy sutil, con numeros muy bajos
* Los charged shot no dañan al player (deberian matarlo directamente, quitarle toda la vida) **(Hecho)**
* A veces suena el sonido de alarma **(Ya no hay estado de alarma, eliminado)**
* La TimeBomb deberia funcionar algo diferente durante el TimeWarp, deberia durar mas (3 seg) y seria posible q ralentizara un poco menos (la mitad)? **(Hecho)**
* Los KAMIKAZES estan del reves, no tienen ojo, eso es el propulsor, su cara son solo pinchos **(girados)**
* Los kamikazes tienen 2 sistemas de particulas propios, uno de cuando se disparan y otro q es un propulsor mientras bajan contra el player **(Hecho)**
* El PS_Alert no se tiene q activar si el player muere, si no, se ven las llamas del avion sin avion **(Hecho)**
* Al entrar en TimeWarp durante el miniboss q ya se vaya para abajo lentamente la tierra para evitar q se quede en pantalla mucho rato porque el player no mate al miniboss y de la vuelta y se nos vea el truco **(ahora baja cuando toca)**
* Los ghost estan demasiado separados, deberian "imitar" antes al jugador, casi la mitad de lo de ahora **(hecho)**
* Los ghost dejan de verse a veces **(ahora se destruyen correctamente)**

    * Poner barras verticales escalables (bien grandes) pegadas a los lados, haré una imagen en el GDD **(Hecho)**
    * Que la barra de vida parpadee a ROJO si estas a 0 de vida y activar La viñeta(vignette) roja del postprocesado hasta q recuperes vida (lo suyo seria q oscilara el valor aumentado y bajando como si fuera un latido)  **(Hecho)**
    * cada vez q recibes un impacto activar la viñeta roja del postprocesado durante 0,1s (lo suyo seria q decayera lento para para suavizar) **(Hecho)**
    * Dentro del agujero negro al enfrentarse al Boss final cambiar el post procesado Normal al MagneticStorm **(Hecho)**
* El boss aparece por debajo al cabo de unos segundos (Batalla Final) y activamos la musica del boss
* Torre Eiffel mesh collider **(Hecho, no puede ser convexo)**

Leaderboards: (hecho)
* Se puede entrar en modo InputScore si: Personaje pierde todas las vidas o finaliza el juego (Préviamente entra en escenas End o bién, GameOver para dar feedback) Estos casos deben superar a las puntuaciones marcadas más abajo.
* Con mando boton A confirmar letra si finaliza las x3 letras automáticamente aparece showscore. Botón B tira para atrás una letra.
* Teclado solo deja confirmar, mañana pongo backspace para tirar atrás.
* Para setear las scores. Se crea un archivo automático si pasa por escenas de inicio.
* El archivo a modificar o eliminar para setear scores se encuentra en %appdata% tirar una folder atrás quedaría más o menos de la siguiente manera: _**C:\Users\Administrator\AppData\LocalLow\DefaultCompany\Blackhole\score.dat**_ os recomiendo abrir archivo con notepad++ por los saltos de línea especiales. (Lo comento porque actualmente estan muy elevadas y es difícil superar esas puntuaciones)

***

### Need for playtesting (Done)
* Una tecla para avanzar por los puntos del juego o retroceder (el + y el - del teclado numerico por ejemplo, q si le das al - reinicies el actual y si le vuelves a dar vayas al anterior punto) **(lo de hacer "tocar el - otra vez" es un percal , es mas ya hay teclas para pasar entre stages que son la "L" y la "P")**
* Que con el 1, y 3 se pueda elegir velocidad (y salgan los ghost o se vayan segun toque) **(hecho)**
* Tecla para inmortalidad (el "0" por ejemplo) **(hecho)**
* Recolocar al jugador cuando hay cambios de camara **(hecho)**
* boton skip en el briefing (Hecho Francesc)

***

### Por concretar
* Parece q tiene algo de aceleracion el player, y deberia ser velocidad constante , q para esquivar en estos juegos se necesita input input instant
* los ghosts no se inclinan
* los ghosts no se paran de mover exactamente cuando lo hace el jugador, se mueven un poquito mas

***

### Various Links:

* **Time Bomb, explosions, and more:** KY Magic Effects Free
* **Diablo3 Health effect:** https://simonschreibt.de/gat/diablo-3-resource-bubbles/