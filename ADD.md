En esta página vamos a definir nuestro proyecto teniendo en cuenta el porqué de las decisiones tomadas en cada uno de los apartados y procesos para dar a conocer nuestros procedimientos y sus razones. 

Se nos presentan las historias de usuario [[HU1]](https://github.com/T-ASAPP/T-asapp/issues/22) y [[HU2]](https://github.com/T-ASAPP/T-asapp/issues/27) para las que vamos a buscar obtener el PMV (producto mínimo viable) nuestro objetivo será ofrecer una solución de manera eficiente para ello hemos decidido usar   [elección del lenguaje de programación](https://github.com/T-ASAPP/T-asapp/issues/32)

La decisión más meditada que se ha tomado, que ha sido la del lenguaje, ha conllevado un debate que giraba principalmente acerca del conocimiento de los distintos miembros del equipo de los distintos lenguajes de programación, a la vez que analizábamos cuál era más útil en base a las necesidades que planteaba en una primera instancia las HU. Esta decisión podría conllevar ciertos riesgos, como el bloqueo, retraso o la lentitud en el desarrollo de ciertas tareas por el no conocimiento y la adaptación a este "nuevo" lenguaje para la mayor parte del grupo, pero a su vez este mismo riesgo pesaba como una cuestión positiva por el mayor aprendizaje que conlleva este proceso.

En el momento actual nos encontramos con la MS0, que consiste en modular los problemas de la HU1 y la HU2. Esta cuestión principalmente lo que conlleva es general la primera estructura de nuestro programa, donde se han modulado los principales objetos valor y la relación entre los mismos. 

En este caso, la principal estructura se basaba en entender lo que era una receta, que es quizás el objeto valor principal sobre el que trabajamos. Una receta a su vez se compone de dos partes principales, la lista de ingredientes (con sus cantidades correspondientes), y la lista de la preparación (con los ingredientes que se usa en los distintos pasos).

Por otro lado, desarrollamos la entidad del programa, que en este caso definimos que es el Recetario. El Recetario es donde se almacenan las recetas y donde poder desarrollar un filtro de las mismas. Dentro de esta última cuestión, la del filtro, es donde entraría la principal cuestión de la HU1 (la búsqueda de recetas tradicionales). 

En cuanto al lenguaje, seguimos la guía de estilo PEP 8, que establece las convenciones y recomendaciones para escribir código Python de manera consistente y legible. Estas son los puntos que consideramos más relevantes para el desarrollo de nuestro código:

> 1. Indentación: Utilizar 4 espacios por nivel de indentación en lugar de tabulaciones.
> 2. Longitud de línea: Limitar las líneas de código a 79 caracteres para una fácil lectura.
> 3. Nombres de variables: Usar minúsculas para los nombres de variables y separar palabras con guiones bajos (snake_case).
> 4. Nombres de clases: Usar CamelCase para los nombres de clases.
> 5. Constantes: Escribir constantes en mayúsculas con guiones bajos.