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

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/4.PNG)Imagen 4
![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/5.PNG)Imagen 5
![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/6.PNG)Imagen 6
