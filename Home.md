![logo](https://github.com/aigora/twIQ_2021-snake-tripulantes/blob/master/logo.png)



🖥Bienvenido a la wiki de twIQ_2021-snake-tripulantes!🖥

1️⃣ Para empezar quiero poner en contexto por lo que ha pasado este grupo, nada mas empezar el trabajo un compañero de los tres que éramos abandono la carrera y tuvimos que seguir ayudándonos entre nosotros mi compañera Katty y yo, los dos juntos y como un equipo hemos trabajo y lo hemos dado todo para sacar este trabajo adelante, así que espero que os guste a todos este proyecto y que os divirtáis muchísimo porque para eso lo hemos creado.

2️⃣ Comenzando el programa podemos observar todas las bibliotecas creadas y todas las variables del programa definidas con su respectiva cantidad, mas adelante encontramos tres estructuras: las dos primeras estructuras tratan de la puntuación conseguida en cada partida, y la lista de las mejores puntuaciones, de los jugadores cuyos puntos hayan sido los máximos en el momento; la tercera estructura, trata de la propia estructura de la serpiente del juego, sus dimensiones, su velocidad, su tamaño, etc. Después de las estructuras tenemos un menú, dos bools y doce voids para los ficheros de la lista de las puntuaciones, para el marcador, para la comida y para la posición de la snake (todo este proceso realizado por Katty).

![bibliotecas](https://github.com/aigora/twIQ_2021-snake-tripulantes/blob/master/Image/bibliotecas.png)

3️⃣ Mas avanzado el proceso encontramos un main para cargar la lista de las puntuaciones, un bool para poder verlas, y lo mas importante en este paso un while, dentro de este while hay un int para el menú y la funcionalidad básica, un switch case, si es igual a cero, es para acabar la partida, si es case igual a 1, empieza la partida y se crea una snake para empezar el juego, y se genera el cuadro por el que se puede mover la snake, dentro de este case, hemos introducido un while el cual nos sirve para las coordenadas de la snake, y las teclas que se deben usar para poder moverse esquivarse a si misma y poder coger la comida para conseguir mas puntuación, fuera de este while pero dentro del case igual a 1, tenemos el marco de haber perdido, guardar tu puntuación en la lista y poder empezar de 0. Por último el case igual a 2, sirve para mostrar las puntuaciones obtenidas en la partida y poder compararla con las de otros jugadores, va a haber muchas "peleas" para conseguir el primer puesto 😉 (este proceso lo ha realizado Antonio).

![Marcador de puntuaciones](https://github.com/aigora/twIQ_2021-snake-tripulantes/blob/master/Image/marcador%20de%20puntuaciones.png)

4️⃣ Una vez hecho todo este proceso, empezamos con el menú de opciones, en el cual aparecen 4 opciones: la primera, es la opción de salir del juego (opción que no se va a utilizar de manera frecuente); la segunda, es la mas importante, y es la de entrar al juego, la tercera es para que puedas ver las puntuaciones de los demás jugadores, o la tuya si eres uno de los mejores, y la ultima opción, es la cuarta y es la que sirve para escribir la opción que deseas ejecutar, 0 si es salir, 1 si es jugar y 2 si es ver la lista de puntuaciones. 

![menú de opciones](https://github.com/aigora/twIQ_2021-snake-tripulantes/blob/master/Image/Menu%20de%20opciones.png)

5️⃣ Fuera del menú, hemos introducido un bool para cargar los ficheros de las puntuaciones y para guardarlo en el archivo con un nombre (el elegido por el jugador, muy importante, SIN ESPACIOS) y el valor que haya conseguido(el numero de frutas que se haya comido sin morir), después guardamos el fichero con un void y dentro de este un bucle con el mismo archivo para guardarlo cuando no estés conectado y se reinicie el juego. Para guardar la puntuación hemos utilizado otro void con las listas de puntuaciones, introduciendo dentro un condicional de if else, dentro del if escribir el nombre para guardarlo junto a la puntuación, en el else hemos pensado que a lo mejor llegaba un punto en el que el programa no admitiera otras puntuaciones, así que nos hemos adelantado y hemos dado una opción para poder borrar otra puntuación menor y poder incorporar la tuya, dentro de este else esta el do while para hacer lo anterior pero con la puntuación nueva. Por ultima referido a las puntuaciones creamos un void para crear el marcador de las puntuaciones poniendo detalles para que quede un pco mas bonito y especial (parte realizada por Katty).

6️⃣ Ya casi terminando creamos un void con un gotoxy para las coordenadas de la serpiente de los marcos y de la comida, pintamos el marco por el que va la snake poniendo las coordenadas que queremos, además, pintamos también el marcador de los puntos, con la palabra puntos en vertical y cambiándolas de color también. En otro void guardamos la posición del cuerpo de la snake, en otro distinto dibujamos el cuerpo con las dimensiones definidas en el principio del programa y otro mas para borrarlo cuando se choque con el muro del rectángulo. A parte de todo eso generamos otro void con teclear para insertar un switch case dentro de in if en el que daremos valor a las teclas para moverse: case ARRIBA (flecha hacia arriba del teclado), case ABAJO (flecha hacia abajo del teclado), case DERECHA (flecha derecha del teclado) y por ultimo case IZQUIERDA (flecha izquierda del teclado). (parte realizada por Katty).

![juego](https://github.com/aigora/twIQ_2021-snake-tripulantes/blob/master/Image/juego.png)

7️⃣ Para terminar hacemos un void para indicar la comida, para ello realizamos un if con gotoxy y un bucle, para que el cuerpo de la comida aparezca aleatoriamente por el rectángulo de juego hasta que el jugador pierda, cada vez que se coma una comida a la snake se le sumara uno en su cuerpo, es decir, se hará mas larga, así el juego será un poco mas complicado. Y por ultimo, hacemos un bool con game over, para terminar el juego y dejar de manejar la serpiente y volver a elegir una de las opciones del menú (realizado por Antonio).

Esta ha sido la descripción de nuestro juego de snake, espero que te hayan entrado muchas ganas de jugar a nuestro juego, si es así espero que te lo pases genial jugando. Un saludo y mucha suerte ❤. 

A POR LA MEJOR PUNTUACIÓN!!! 🤟🏼.


**Diagrama de flujo**

![diagrama de flujo](https://github.com/aigora/twIQ_2021-snake-tripulantes/blob/master/Image/diagrama%20de%20flujo.png)

 





