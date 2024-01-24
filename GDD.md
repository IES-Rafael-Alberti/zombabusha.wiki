# Zombabusha (proyecto para la Global Game Jam)

## Presentación

Como todas las madres, Babusha Mom emplea su zapatilla cuando su hijo hace demasiadas trastadas por la casa. Solo que esta tiene una particularidad: se convierte en zombi cuando se cabrea. Siendo así, no funcionan los métodos normales que un niño emplearía para escabullirse, sino que hay que buscar otras tácticas. Como Babusha Kid, podrás moverte a lo largo de la casa y poner trampas para que la Zombabusha mitigue su cabreo y vuelva a ser Babusha Mom. ¿Cómo? Como ha perdido la cabeza, no se fijará en los obstáculos que encuentre a su paso, por lo que puedes ralentizarla haciendo que caiga. Además, su humor se ha vuelto también peculiar por lo que para que el cabreo desaparezca debes hacerla reír con bromas que puedes colocar en las estancias.

## Lore (posible)

Después de haber estado haciendo limpieza de su isla en _What a Waste!_, Babusha Kid rompe accidentalmente un barril tóxico que libera un gas que convierte en zombi a todas las madres del lugar cuando se cabrean. Como ha hecho varias trastadas en casa, al volver su madre le pondrá en un serio aprieto. La única manera de que vuelva a ser normal es hacerla reír.

## Datos

* Título: Zombabusha
* Plataforma: PC
* Audiencia: Gamers Casuales, Survival Horror.
* Rating: E for everyone
* Lanzamiento: 9/2/2024

## Gameplay

### Estructura básica

* Se trataría de hacer un Five Nights at Freddy muy simplificado y con la particularidad de que puedes vencer al "boss". 
* El escenario es la casa y puedes moverte de una habitación a otra. En total habría cuatro: baño, salón, cocina y dormitorio. Habría que ver si puedes moverte de un sitio a otro libremente o de una habitación solo puedes acceder a otras. 
* Las cámaras serán fijas (tipo Resident Evil).
* En cada habitación puedes esconderte o colocar una broma-trampa.
* El control del niño no es en tiempo real, sino eligiendo opciones. Estas se podrían escoger con un menú o pulsando una tecla determinada del teclado. 
* La madre se moverá por toda la casa y si te atrapa el juego acaba (con un babushaso). 
* La victoria se logra cuando consigues que la madre abandone el estado zombi. Para ello cuenta con una barra de energía (o nivel de enfado) que debe llegar a 0.
* El niño tiene también un nivel de nerviosismo. Cuanto más aumente más ruido hará y la madre irá más rápido a por él.

### Variables
* **Escondites**: Habría uno por habitación. Si te escondes, la Zombabusha no te verá, pero pasado un tiempo te pondrás nervioso, harás ruido e irá a por ti. Por ello tienes que salir y cambiar de habitación.
* **Obstáculos "Tropezables"**: Como has dejado la casa desordenada, habrá elementos que pueden hacer caer a la Zombabusha. Esto es un arma de doble filo, perderá energía, pero la caída hará que el niño se ría y la madre vaya a por él.
* **Tiempo**: Cuanto más tiempo pase en la partida, más nivel de nerviosismo, haciendo que la madre vaya más rápido a por él.
* **Bromas**: Las dejas colocadas en cada habitación y al encontrarlas la madre se ríe y pierde energía / nivel de enfado.
* **"Estratagemas"**: La madre hará uso de estratagemas para que el niño salga (dirá que le va a hacer un regalo, por ejemplo). Aumentarán el nivel de nerviosismo del niño.
* **Transiciones**: Cuando pasas de una habitación a otra, si estás más nervioso harás más ruido con tus pisadas. Los cambios entre un escenario y otro se verán con pantalla en negro y ruido. Podrás encontrarte por sorpresa a la Zombabushaen una habitación, siendo Game Over.

## Controles

Podrían ser con un menú con selector de opciones al estilo de una aventura gráfica o bien con una tecla de entre las que que aparecen en pantalla.
Las opciones cambiarán en función del contexto.

### Game Flow
* Comienzas en el salón. Zombabusha no está en la habitación. La lámpara de pie (tropezable) está tirada en el suelo. Opciones:
    * Ir al baño  
    * Ir al dormitorio
    * Ir a la cocina
    * Esconderte detrás del sofá
    * Levantar la lámpara
    * Colocar broma trampa
* Vas a la cocina. Hay agua en el suelo. Opciones:
    * Ir al baño  
    * Ir al dormitorio
    * Ir al salón
    * Esconderte debajo de la mesa
    * Recoger el agua con la fregona
    * Colocar broma trampa
* Te escondes bajo la mesa. Aparece la Zombabusha. Opciones:
    * Quedarte
    * Salir
* Si sales y no te ve:
* Vas a la cocina. Hay agua en el suelo. Opciones:
    * Escapar al baño  
    * Escapar al dormitorio
    * Escapar al salón

# Evolución

Se podría mejorar con un control por voz en el que indicaras al niño qué hacer y un sistema de IA que detectara lo que dice el player y si este se ríe. Esto podría ser un USP. Se haría en un servidor dedicado a ello que se llamaría durante el juego. Habría que ver la latencia. 