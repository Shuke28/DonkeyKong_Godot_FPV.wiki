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

**f. MARTILLOS**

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

A este nodo se encuentra afiliado el script Martillo.gd, donde se comienza inicializando las siguientes variables:

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/24.PNG)Imagen 24

Está compuesto también por las funciones _ready(), get_pos(), _physics_process() que se describen a continuación:

**_ready()**
- Esta función se ejecuta sólo una vez en el programa y es donde aplicamos la función con la que creamos nuestro script de variables globales.
- Mario puede estar orientado a derecha o izquierda y, según la orientación, es a dónde se lanzará el martillo, por lo que hacemos uso de un marcador actualizado por Mario.gd y cambiamos el ángulo inicial respecto a este.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/25.PNG)Imagen 25

**get_pos()**
- En esta función se actualizará la posición del martillo según las fórmulas (1) y (2).

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/26.PNG)Imagen 26

- Para la posición en y se aplicó el negativo por la configuración del plano que maneja Godot Engine:

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/27.PNG)Imagen 27

**_physics_process(delta)**
- En esta función en particular, Godot nos da un marcador del tiempo con que trabajar (delta), este se manda como parámetro a la función get_pos(), posteriormente utilizamos move_and_slide() para posicionar el martillo en la pantalla según vayamos actualizando pos.
- El sprite del martillo es rotado durante el vuelo, lo cual da una sensación de pesadez al martillo.
- Liberamos la memoria con queue_free() si el martillo toca el piso y mandamos llamar a la variable global b para avisar que ya no hay ningún martillo en la escena.

**b. BARRIL**
Este nodo es de tipo RigidBody2D, lo que nos permite jugar con sus propiedades hasta cierto punto y cumplir con su funcionalidad en el juego de “alocarse”, esto con la única finalidad de agregar complejidad.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/27_5.PNG)Imagen 27_5

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/28.PNG)Imagen 28

Tiene como script afiliado a Barril.gd, el cual está compuesto por las funciones _ready(), _physics_process(delta) e _integrate_forces(state):

**_ready()**
- En esta función se aplica una fuerza con valores en el vector de (200, 0) N, esto para dar la ilusión de ser lanzado en un inicio por Donkey Kong (Esta escena será instanciada por ese nodo, explicación más adelante).

**_physics_process(delta)**
- Como cuerpo rígido, ya que no lo podemos modificar, Godot nos permite acceder a la posición y velocidad instantánea del nodo, por lo que al llegar a una velocidad 0 en x, aplicamos una fuerza en el centro del nodo de (-100, 80) N, esto da la sensación de que está descontrolado y no podamos predecir el movimiento, a menos que conozcas el código.

**_integrate_forces(state)**
- Esta función nos permitirá detectar las colisiones del barril siendo el valor state el que nos proporcionará aquellas fuerzas con las que ha colisionado.En el ciclo for detectará aquellas fuerzas con las que está colisionando.
- Si el objeto con el que tiene colisión está dentro del grupo llamado Martillo, el barril colisionado se libera con queuwe_free().
- Si el objeto con el que tiene colisión está dentro del grupo llamado Player, la variable global vida_mario se le resta el valor de 1.

**c. MARIO**
Este nodo es un Kinematic Body 2D y será nuestro actor principal, el usuario puede desplazarse por las plataformas, hacer que salte, lanzar martillos y rescatar a Peach (princesa). El script afiliado a este nodo, Mario.gd, es el más extenso del programa por la implementación de las funcionalidades mencionadas anteriormente, tiene las siguientes variables iniciales:	

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/29.PNG)Imagen 29

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/30.PNG)Imagen 30

Y sus funciones se describen a continuación:
**_physics_process(_delta)**
- Esta función es el núcleo de nuestro script, comenzando por el código de aplicar gravedad a Mario, esta se da incrementando el valor de gravedad en motion.y. 

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/31.PNG)Imagen 31

- El deslizamiento de Mario depende de dónde se encuentre, es decir, sólo puede saltar cuando se encuentre en el piso, sólo se puede subir cuando se encuentre en una escalera, pero se puede deslizar de izquierda a derecha y lanzar martillos cuando sea.

- Deslizar izquierda/derecha
- Se comienza actualizando un marcador de variables_globales.gd que se utiliza para saber hacia dónde está orientado Mario.
- Se voltea el Sprite de Mario hacia el lado al que esté caminando según la entrada del usuario; ui_right para tecla , ui_left para tecla 
- La línea $AnimationPlayer.play() corre la animación preprogramada con los sprites, en este caso Walk.
- Finalmente se incrementa la posición horizontal en motion.x, se puede notar que se toma el valor más pequeño entre el incremento de 
x + ACELERATION  y MAX_SPEED para evitar que Mario se mueva demasiado rápido y dificultar la precisión del usuario.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/32.PNG)

Imagen 32

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/33.PNG)

Imagen 33

**Saltar**
- Primero se verifica que Mario esté sobre el piso.
- De tener de entrada la tecla Espacio (ui_accept), Mario salta y se reproduce el sonido correspondiente.
- lerp() disminuirá la animación de caída un 50% para que no se vea como si apareciera en otro lugar de repente.
- Caerá libremente debido a la línea ya descrita (gravedad)

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/34.PNG)Imagen 34

**Disparo**
- En este caso, al presionar la tecla Enter (definida manualmente como d en configuración del programa), se mandará llamar a la función shoot()

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/35.PNG)Imagen 35

Escaleras
- on_ladder es una variable actualizada por una señal conectada entre Mario  y el Area2D parte del nodo de escaleras, esta nos avisa cuando si puede o no subir una escalera cuando se presiona la tecla . 
- Por puros fines funcionales, la gravedad se hace 0, esto es necesario para que realmente el jugador pueda subir, vuelve a la normalidad cuando el jugador sale del Area2D.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/36.PNG)Imagen 36

**Muerte/Ganó**
- Aquí nuevamente se utilizan las variables globales para reiniciarse según el tipo de muerte que tenga Mario (por tiempo, resta de vidas o vidas terminadas) o si gana.
- Al ser resta de vidas se verifica si Mario ha muerto, se le resta una vida. Se le vuelve a “dar vida”, por decirlo de alguna forma, posicionándolo desde el comienzo del nivel.
- Al ser muerte definitiva, se manda llamar a la función reinicia()
- Cuando Mario gana, nos avisa la variable g_b de variables globales, se  manda llamar a la función reinicia(), actualizamos g_b y regresamos a la escena principal del juego, dónde el usuario decidirá si quiere volver a jugar.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/37.PNG)Imagen 37

**reinicia()**
- Esta función se utiliza para reiniciar todas las variables globales correspondientes a las vidas y barriles del juego.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/38.PNG)Imagen 38

**shoot()**
- Esta función es utilizada para disparar, pero lo que la describe mejor es instanciar, ya que es precisamente lo que hace cuando se manda llamar al presionar Enter.
- Lo primero es ‘avisar’ en las variables globales que hay un martillo en la escena, a través de b, instanciamos las escena de martillo y la posicionamos donde se encuentre Mario.
- Hay que notar la variable p de variables globales, la cual sumamos a la posición, para que el martillo no salga directamente desde el centro de Mario, sino unos píxeles más en frente de él.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/39.PNG)Imagen 39

**DONKEY KONG**
- Este nodo es un Kinematic Body 2D y es nuestro villano, su función es lanzar los barriles para que se desplacen por las plataformas. El script que está afiliado a este nodo es el de DonkeyKong.gd, su única variable inicial se muestra a continuación (Imagen 41):

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/40.PNG)Imagen 40

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/41.PNG)Imagen 41

Sus funciones son las siguientes:
**ready()**
- Esta función se ejecutará al principio y cuando se inicia el juego, solo contiene el valor de t que será 0.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/42.PNG)Imagen 42

**lanza_barril()**
- Esta función se usa para que Donkey Kong lance los barriles, instancia la escena de los barriles, y así parece que los lanza por un lado. 

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/43.PNG)Imagen 43

**_process(delta)**
- Siendo la función de proceso principal de nuestro Donkey Kong, la labor es verificar el lanzamiento de los barriles que serán lanzados 100 ciclos mientras no sobrepase el valor de 25, ya que 25 barriles solo son los que lanzará personaje. Además incrementa la variable global barriles que contará los barriles que se han lanzado.
- El segundo if verifica que si se lanzaron los 25 barriles, el personaje cambiará de animación, mientras siga lanzando barriles hará la animación de lanzar barriles.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/44.PNG)Imagen 44

**e. ESCALERA**
- Este es un nodo Area2D que es hijo de nuestra escena principal Game. La función es detectar las escaleras que están posicionadas a lo largo del nivel por medio de un CollisionShape2D.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/45.PNG)Imagen 45

**_on_esc_body_entered(body)**
- Esta función detectará si hay una colisión de cuerpos en las escaleras a lo largo del nivel en especial con el nodo llamado “Mario”. Si la hay, cambia el valor de on_ladder a true, que se encuentra en el script de Mario.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/46.PNG)Imagen 46

**_on_esc_body_exited(body)**
- En este caso, si un cuerpo deja de estar en contacto con las escaleras es detectado, en especial para el nodo llamado “Mario”. Si no hay colisión cambia el valor de on_ladder a false, que se encuentra en el script de Mario.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/47.PNG)Imagen 47

**NODE**
- Esta escena será la encargada de mostrar la pantalla de inicio y su script asociado es el de Node.gd el cual solo consta de una sola función.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/48.PNG)Imagen 48

**_on_Button_pressed()**
- La pantalla de inicio consta de un botón, si este es presionado se reproduce el sonido de inicio además de cambiar la escena a Game, en donde se encuentra el juego.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/49.PNG)Imagen 49

**g. PRINCESA**
- Esta escena es un Area2D que estará situada en la cima de las plataformas del nivel, su script asociado es el de Princesa.gd y tendrá dons funciones:

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/50.PNG)Imagen 50

**_ready()**
- Función que se ejecuta al principio y su funcionalidad es reproducir la animación de la princesa con $AnimationPlayer.play(), la cual consiste en voltear de derecha a izquierda.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/51.PNG)Imagen 51

**_on_Princesa_body_entered(body)**
- El trabajo de esta función es detectar la colisión con un objeto, en donde se especifica si se detecta el nodo llamado “Mario”, si es así se actualizan tres variables globales: 
- gano, que incrementa el valor de juegos ganados. 
- g_b, un booleano que cambia su valor a true, que nos dice que Mario ha ganado.
- donkey_die, un booleano que cambia su valor a true, y nos dice que Donkey Kong ha perdido.

![](https://github.com/Shuke28/DonkeyKong_Godot_FPV/blob/master/documentacion/figuras/52.PNG)Imagen 52

