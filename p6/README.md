# PRACTICA 6: Localización con Filtro de Partículas

## Introducción

Esta práctica se basa en programar un robot para que pueda **localizarse dentro de un mapa conocido utilizando el láser y la odometría**. Al empezar, el robot desconoce en qué parte de la casa está y hacia dónde mira. Para resolverlo he utilizado un **filtro de partículas de Monte Carlo** en Unibotics.

Cada partícula representa un sitio y una orientación posibles. A medida que el robot avanza y gira, actualizo las partículas con la odometría. Después comparo lo que mide el láser con lo que vería el robot desde cada una de esas posiciones.

## Objetivos

- Principal: Crear un **filtro de partículas** para estimar la posición y la orientación del robot dentro del mapa.
- Secundarios: Repartir las partículas por las zonas libres, actualizarlas cuando el robot se mueva y representar sus pesos en la interfaz para ver cuáles encajan mejor con el láser.
- Comprobar el resultado comparando la **pose estimada** con la **pose real de Gazebo**.

## Resultado

He ido haciendo la práctica por partes. Primero comprobé que podía dibujar una partícula en el mapa y que, al cambiarle el peso, cambiaba lo visible que era. Después generé la nube completa y añadí el giro, el avance, la comparación con el láser y el remuestreo.

En las primeras pruebas, la flecha estimada saltaba entre habitaciones. Revisando el bucle encontré que **la odometría anterior se quedaba siempre en `None`**. El robot avanzaba y giraba, pero el bloque que debía aplicar ese movimiento a las partículas nunca llegaba a ejecutarse.

Al corregirlo, las partículas ya se movían con la odometría, pero en la última prueba seguía apareciendo muchas veces **`Pose ambigua`**. En la nueva versión he cambiado el recorrido y la forma de comparar los grupos de partículas. Me queda comprobar en Gazebo si estos cambios permiten mantener la estimación cerca de la pose real durante varios tramos seguidos.

La nube empieza repartida por toda la casa. Con cada avance y giro, las partículas que mejor encajan van destacando. Cuando un grupo reúne suficiente peso, aparece la **flecha verde** con la estimación. La **flecha roja** muestra la pose real del robot y me sirve para comparar las dos en el mapa.

Los valores que he dejado en la nueva versión son:

| Parámetro | Valor |
| --- | --- |
| Partículas al inicio | 350 |
| Partículas nuevas al azar cada vez que se remuestrea | 20 |
| Rayos del láser que comparo | 11 |
| Alcance utilizado en la comparación | 3 m |
| Separación entre puntos de un rayo simulado | 2 cm |
| Peso mínimo del grupo para mostrar una estimación | 45 % del peso total |
| Ventaja mínima sobre el grupo alternativo | 15 puntos porcentuales |


**Vídeo corto del funcionamiento:**


https://youtube.com/shorts/nS1-5aD1HKQ?feature=share

## Detalles

### Creación de las partículas

Primero cargo la imagen del mapa y utilizo NumPy para localizar los píxeles blancos, que corresponden al suelo libre. Para cada partícula escojo un píxel al azar, lo paso a coordenadas de Gazebo y le doy una orientación aleatoria entre **−180° y 180°**.

Las 350 partículas empiezan con el mismo peso, **1 dividido entre 350**, porque al arrancar todas son posibles. Al trabajar con la imagen uso el orden **fila, columna** que comprobé con las pruebas del mapa.

### Movimiento con la odometría

En cada vuelta guardo la posición y la orientación que indica la odometría. Cuando llega la siguiente lectura calculo cuánto ha avanzado el robot, cuánto se ha desplazado hacia un lado y cuánto ha girado.

Aplico ese movimiento desde la orientación de cada partícula. Por ejemplo, si el robot avanza 20 cm, una partícula que mira hacia la izquierda del mapa avanza esos 20 cm hacia la izquierda. Si la nueva posición cae en una pared, esa partícula pasa a tener **peso cero**.

Para recoger lecturas desde sitios distintos, el robot avanza por tramos mientras tiene espacio. Si detecta un obstáculo a **55 cm o menos** en el sector frontal, se para. Si al empezar el tramo siguiente todavía tiene el paso bloqueado, gira hacia el lado con más espacio. Al terminar el movimiento espero un poco antes de comparar los rayos.

### Comparación con el láser

Utilizo **11 rayos**, desde **−75° hasta +75°**, con uno cada 15°. El índice 90 corresponde al rayo que apunta de frente. Para saber lo que vería cada partícula, recorro esos mismos rayos en el mapa en pasos de **2 cm** hasta llegar a una pared o al límite de **3 m**.

Después comparo las distancias simuladas con las del láser real. Por ejemplo, si el robot mide **0,8 m** de frente y una partícula predice **0,9 m**, la diferencia es pequeña. Si otra predice **2,5 m**, recibe una penalización mayor.

Convierto la diferencia de cada rayo en una puntuación. He dejado un mínimo para esa puntuación, de forma que un rayo que se desvía mucho tenga un efecto limitado. Combino las puntuaciones de los rayos y **multiplico el peso que ya tenía cada partícula por el resultado**. Después ajusto todos los pesos para que sumen 1. Así, una posición que encaja con varias lecturas seguidas tiene más opciones de mantenerse en la nube.

### Remuestreo

Cuando el peso se concentra en pocas partículas, hago un sorteo para generar la siguiente nube. Las de mayor peso tienen más opciones de salir y una misma partícula puede salir varias veces. Tras el sorteo, todas vuelven a empezar con el mismo peso.

A las copias les doy una pequeña variación en la posición y en el ángulo para que puedan explorar alrededor. También añado **20 partículas al azar** por todo el mapa en cada remuestreo, por si el grupo que domina está en la habitación equivocada. Si todas las partículas pierden su peso, vuelvo a repartir la nube por las zonas libres.

### Estimación y representación

Para estimar la pose, busco el grupo de partículas que más peso reúne. Agrupo las que están cerca y miran en una dirección parecida. Actualizo la **flecha verde** con la media ponderada del grupo cuando reúne al menos el **45 % del peso total** y aventaja al grupo alternativo por **15 puntos porcentuales** como mínimo. Si la pose sigue siendo ambigua, la consola muestra el apoyo de ambos grupos y la flecha conserva la última estimación, si ya había una.

Para dibujar las partículas, divido cada peso entre el mayor peso visible. Así, la de mayor peso sale con el **azul más intenso** y las demás se ven más transparentes según su peso. Cuando todas pesan lo mismo, se ven igual. En la consola también muestro el error en **centímetros** y en **grados** usando la pose real de Gazebo solo para comprobar el resultado.

### Problemas que he tenido

- **Las partículas casi no se veían.** Con pesos pequeños, las flechas azules eran muy transparentes. Lo arreglé escalando la intensidad al dibujarlas.
- **Algunas partículas aparecían en las paredes.** Al principio pasaba la fila y la columna en el orden equivocado. Hice pruebas con una sola partícula hasta comprobar cómo se correspondían los píxeles con el mapa de Gazebo.
- **El mapa parpadeaba al girar.** Vi que las flechas cercanas al borde coincidían con la aparición de la barra de desplazamiento. Dejé un margen de **40 píxeles** al dibujar, de forma que el láser sigue usando el mapa completo.
- **La pose estimada saltaba a otras habitaciones.** El fallo principal fue que faltaba actualizar la referencia de la odometría. También cambié la estimación para tener en cuenta el peso de un grupo de partículas y la información acumulada de varias lecturas.

El bucle utiliza **`Frequency.tick(10)`** para regular la ejecución a una frecuencia objetivo de 10 Hz.
