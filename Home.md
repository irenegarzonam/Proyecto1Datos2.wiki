Instituto Tecnológico de Costa Rica
Área Académica Ingeniería en Computadores
CE2103 - Algoritmos y Estructuras de Datos II
# Proyecto 1 - Crazy Breakout
Segundo Semestre 2021


## Objetivo General
Desarrollar una aplicación utilizando el lenguaje de programación C++. 

## Objetivos Específicos
* Aplicar conceptos de manejo de memoria.
* Investigar y desarrollar una aplicación en el lenguaje de programación C++
* Implementar una solución utilizando programación orientada a objetos en C++.
* Implementar una arquitectura Cliente-Servidor en C++
* Aplicar patrones de diseño en la solución de un problema.

## Descripción breve del problema
Breakout es un videojuego desarrollado por Steve Wozniak en el año 1976 y consiste en una barra ubicada en la parte inferior de la pantalla, la cual es controlada por el jugador intentando no dejar que un balón de color blanco salga por la parte inferior de la pantalla. La idea es que la bola haga contacto y destruya los bloques que se encuentran en la parte superior de la pantalla. El color del bloque determina la puntuación que se obtiene.

![](https://github.com/irenegarzonam/Proyecto1Datos2/blob/main/wiki_images/atari-breakout-google-doodle.jpg)

## Diagrama de clases

![](https://github.com/irenegarzonam/Proyecto1Datos2/blob/main/wiki_images/Proyecto%201%20de%20Datos%202.png)

## Descripción de las estructuras de bases de datos desarrolladas

Utilizamos un modelo de tipo jerárquico, que también tiene características del modelo de red.

Eliminación
Operación de borrado de un registro de la estructura. Se borran los bloques si estos son pegados por la bola y si la bola toca el segmento inferior del juego esta es borrada.

Pila
Para las listas como la de bloques o de vidas(bolas).

## Descripción detallada de los algoritmos desarrollados
Para la elaboración continua de la aplicación, se implementan sistemas de instrucciones o algoritmos con el fin de llegar a una conclusión especifica, esto facilita la fiabilidad de la solución propuesta al proyecto y genera buenas practicas de programación.

### Envió-Recepción de mensajes
Este se base en establecer una estructura de comunicación efectiva según sea el caso de recibir o enviar mensajes, descriptivamente se desarrolla con base al siguiente orden; enviar mensaje- recibir el mensaje- interpretar su significado. Donde independientemente si el mensaje es enviado por el servidor(Host) programado en C++ o el cliente programado en el mismo lenguaje, este seguirá la ruta mencionada.


## Problemas encontrados
Este repositorio nos dio problemas asi que creamos el proyecto desde el inicio, https://github.com/irenegarzonam/Prueba2Proyecto1Datos2


Trabajar con Linux fue todo un desafío, la maquina virtual nos dio muchos problemas y tuvimos que reconstruirla.
 
Además que debido a la virtualidad no nos ayudo a encontrar muchas respuestas