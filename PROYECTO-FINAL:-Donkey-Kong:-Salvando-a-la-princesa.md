# PROYECTO FINAL: Donkey Kong: Salvando a la princesa
Aguilar Camacho Jesús Darío 351488

Ishihara Moros Ariana 354214


## FÍSICA PARA PROGRAMADORES DE VIDEOJUEGOS
Docente: Dra. García Canseco Eloísa del Carme

## DOCUMENTACIÓN
### Objetivos
* Implementar propiedades físicas al juego de Donkey Kong: Salvando a la princesa, de manera que se pueda percibir una sensación de realismo y lógica en los movimientos del jugador (Mario) y los elementos que componen el juego (Barriles, martillos, escenario).

1. **Introducción**

Para este proyecto final, decidimos realizar un videojuego basado en Donkey Kong del año 1981 desarrollado por Nintendo. La idea principal del videojuego se mantiene, utilizando los mismos assets y colores característicos del escenario principal.
Decidimos irnos por este videojuego ya que el recordar viejos tiempos es algo bonito, o simplemente recordar cuando lo jugamos de niños con esos sonidos de 8 bits tan reconocidos, pero quisimos darle un toque diferente con algunos cambios. A Mario le dimos la propiedad que lanzará martillos, para lo que elegimos un tiro parabólico que nos pareció lo más adecuado para justificar el alcance y contrastar con la dinámica del juego. Siendo las fórmulas de posición implementadas las siguientes:

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/formulas.PNG?raw=true)

Donde _v_ es la velocidad inicial, _g_ es la gravedad, _t_ es el tiempo, y  _tetha_ es el ángulo de tiro.

2. **Descripción del videojuego**

El videojuego que desarrollamos consta de un personaje principal llamado Mario, en donde el villano Donkey Kong tratará de derrotar a Mario y así este no pueda salvar a la princesa, que estará en la espera de ser rescatada.
Mario tendrá la capacidad de lanzar martillos para destruir los barriles que Donkey Kong le estará lanzando. También podrá brincar los barriles que rodaran a lo largo de las plataformas y bajarán de plataforma cuando encuentren una escalera.
Una vez Mario llegue con la princesa se reinicia el juego y se aumenta el puntaje a un juego ganado, si Mario es alcanzado por algún barril pierde una vida y regresa al punto de partida, si pierde las tres vidas regresa a la pantalla de inicio y el puntaje de juegos ganados se reinicia a cero.

**a. PANTALLA DE INICIO**

Una vez que iniciamos el juego se nos mostrará la pantalla de inicio (Imagen 1), esta será la pantalla donde muestra el nombre del juego y el botón para iniciar la partida.

![Imagen 1](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/1.PNG)

Imagen 1


**b. BARRIL**

Tiene la capacidad de rodar por las plataformas (Imagen 2) y si se encuentra con una escalera baja a la siguiente plataforma (Imagen 3), cuando cae o choca este rebota. Hay fuerzas aleatorias que actúan sobre ellos para hacer más dinámico el juego.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/2.PNG)
Imagen 2

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/3.PNG)
Imagen 3


**c. DONKEY KONG**

Nuestro villano, que intentará a toda costa que Mario llegue con la princesa Peach para que la rescate, estará lanzando barriles constantemente (Imagen 4 y 5) para poder acabar con Mario. Lanzará un total de 25 barriles, y cuando termine de lanzarlos empezará darse golpes en el pecho (Imagen 6) esperando a que los barriles hagan su trabajo.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/4.PNG)
![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/5.PNG)
![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/6.PNG)

Imagen 4, 5 y 6 (respectivamente)

**d. PRINCESA**

La princesa estará esperando impacientemente con ansias, mientras se mueve de izquierda a derecha en la misma posición,  en la cima de las plataformas (Imagen 7) a ser rescatada por Mario. Cuando llegue Mario aquí (Imagen 8), se adjudica una victoria en el contador de juegos ganados (Imagen 9) y regresa a la _pantalla de inicio_.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/7.PNG)Imagen 7

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/8.PNG)Imagen 8

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/9.PNG)Imagen 9

**e. MARIO**

Nuestro personaje principal desesperado por salvar a su princesa, el amor de su vida, se moverá de izquierda a derecha por el nivel (Imagen 10 y 11). Buscará a toda costa salvarla subiendo plataformas haciendo uso de escaleras (Imagen 12), además de ir destruyendo barriles (Imagen 13 y 14), lanzados por el villano y malvado Donkey Kong, con martillos infinitos que lanzará a diestra y siniestra. También podrá esquivar los barriles brincándolos (Imagen 15) y evitar ser golpeado por estos, ya que si lo golpean (Imagen 16) perderá una vida y será posicionado en el principio del nivel. Si Mario es derrotado rotundamente por los barriles y pierde sus tres vidas, regresará a la _pantalla de inicio_ (Imagen 17), y el contador de victorias arrasadoras será reiniciado.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/10.PNG)
![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/11.PNG)
![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/12.PNG)
![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/13.PNG)

Imágenes 10, 11, 12 y 13 (respectivamente)

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/14.PNG)
![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/15.PNG)
![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/16.PNG)

Imágenes 14, 15 y 16 (respectivamente)

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/17.PNG)

Imagen 17

**f. MARTILLOS **

Estos serán los proyectiles de nuestro personaje principal, Mario, que serán lanzados mientras da un salto. Al chocar con el piso de las plataformas estos desaparecen drásticamente, mientras no desaparezcan Mario no podrá lanzar otro martillo. Tienen la capacidad de acabar con los _Barriles_ lanzados por el Malvado Donkey Kong.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/18.PNG)
![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/19.PNG)

Imágenes 18 y 19 (respectivamente)

**g. SCORE**

Aquí se mostrará el progreso del juego. La cantidad de barriles que el villano está lanzando hasta que llegue a su límite de 25. Los barriles que nuestro héroe principal ha destruido con sus martillos infinitos. El tiempo que consta de 180 segundos, si llega a cero Mario regresa a la _pantalla de inicio_. Aparece el contador de la vida que tiene Mario y su marcador de juegos ganados.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/20.PNG)Imagen 20

3. **Desarrollo del proyecto**

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/21.png?raw=true)Imagen 21

Para comenzar el desarrollo del proyecto nos fuimos enfocando primero en los nodos de menor jerarquía dentro de nuestro diagrama para realizar la gran escena. 
Para comenzar tenemos un script _variables_globales.gd_ en el que se almacenan todas las variables que necesitan y modifican uno o más nodos a lo largo del juego, por lo que este documento no está afiliado a algún nodo en particular ya que se compila automáticamente durante la ejecución del programa.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/22.PNG)Imagen 22

**a. MARTILLO**

Martillo es un nodo KinematicBody2D, lo elegimos hacer de este tipo para tener control total de cada movimiento y reacción del nodo, ya que afecta directamente a los nodos de Barril y Mario. En este elemento del juego aplicamos las fórmulas (1) y (2)  presentes en la Introducción del documento. Estas serán las que calcularán la posición al instante de nuestro martillo con valores iniciales predeterminados y otros dados por la posición de Mario.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/23.PNG)Imagen 23
