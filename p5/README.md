# PRACTICA: Mapeado Láser

## Introducción

Esta práctica se basa en programar un robot para que explore de forma autónoma una nave industrial y vaya construyendo un **mapa de ocupación** con el láser. Al empezar, todas las celdas del mapa son desconocidas. A medida que el robot se mueve, va marcando qué partes están libres y dónde hay paredes o estanterías.

Para colocar cada lectura en el mapa utilizo la posición y la orientación que devuelve `HAL.getOdom()`. También he probado la práctica en tres mundos con distintos niveles de ruido para ver cómo afecta la odometría al resultado.

## Objetivos

- **Principal.** Construir un mapa de ocupación probabilístico combinando las lecturas del láser con la regla de Bayes.
- **Secundarios.** Explorar el almacén evitando obstáculos, dar prioridad a las zonas menos visitadas y comparar los mapas obtenidos con distintos niveles de ruido.

## Resultado

### Mundo con poco ruido

En esta prueba el robot tardó **unos 4 minutos y medio** en recorrer el almacén y reconstruir el mapa. Se distinguen las dos salas, el paso entre ellas y las seis estanterías. Cuando hice la captura, la consola marcaba **110 zonas distintas visitadas**.

**Foto del mapa con poco ruido**
<img width="688" height="892" alt="Screenshot From 2026-12-03 13-16-01" src="https://github.com/user-attachments/assets/432c2aee-d739-42fa-aec4-d6ccb64a9e03" />


<!-- Añadir aquí la foto del mapa con poco ruido. -->

**Vídeo con poco ruido**
https://youtu.be/axWmwcvvvrc


<!-- Pegar aquí, en una línea aparte, la URL del vídeo con poco ruido. -->

### Mundo con ruido medio

Con ruido medio también pude distinguir las dos salas y las seis estanterías. El mapa ya era reconocible hacia los **5 minutos y medio**, aunque dejé la simulación corriendo y saqué la captura tras **unos 15 minutos**, cuando la consola marcaba **221 zonas distintas**.

En esta captura algunas paredes aparecen ligeramente inclinadas y se ven bordes dobles. El robot seguía explorando después de haber dibujado las dos salas, así que el contador siguió aumentando.

**Foto del mapa con ruido medio**
<img width="686" height="932" alt="Screenshot From 2026-12-03 13-54-29" src="https://github.com/user-attachments/assets/beff38eb-8199-4fdf-ac68-ba3aee0d4f94" />

<!-- Añadir aquí la foto del mapa con ruido medio. -->

**Vídeo con ruido medio**
https://youtu.be/e_zIC9n7g9E

<!-- Pegar aquí, en una línea aparte, la URL del vídeo con ruido medio. -->

### Mundo con mucho ruido

En el mundo con más ruido, el mapa me salió bastante peor. Al colocar cada escaneo con una posición y una orientación estimadas, los errores de odometría hacen que las lecturas de una misma pared puedan acabar en sitios diferentes. En el vídeo se aprecia cómo afecta esto al mapa mientras el robot sigue moviéndose.

**Vídeo con mucho ruido**
https://youtu.be/z0Hsiu-8ZEQ
<!-- Pegar aquí, en una línea aparte, la URL del vídeo con mucho ruido. -->

## Detalles

### Lecturas del láser

Primero probé con el robot parado y dibujé un solo escaneo. Después hice que avanzara unos **60 cm** para comprobar si las lecturas que tomaba desde distintas posiciones encajaban en el mapa.

Para cada rayo uso su distancia y su ángulo. Durante las pruebas vi que el ángulo que estaba usando como frente no coincidía con el del robot, así que apliqué una **corrección de −90°** tanto al dibujar como al detectar obstáculos. Después, para dibujar cada rayo, le sumo el `yaw` del robot y convierto el origen y el extremo a píxeles con `WebGUI.poseToMap()`.

### Mapa de ocupación probabilístico

El mapa es una rejilla de **970 filas por 1500 columnas**. Cada celda empieza con una probabilidad de ocupación de **0.5**, que representa una zona desconocida. Trato cada rayo como una línea y actualizo las celdas por las que pasa.

- Si el rayo atraviesa una celda, añado evidencia de **espacio libre**.
- Si el rayo acaba en un impacto, añado evidencia de **obstáculo** en la última celda.
- Si llega al alcance máximo, marco el recorrido como libre. Las zonas detrás de un impacto no reciben información de ese rayo.

Para aplicar la **regla de Bayes** guardo la probabilidad en *log-odds*. Así puedo combinar cada observación con las anteriores mediante una suma. La evidencia de un rayo que pasa por una celda es aproximadamente **−0.41** y la de un impacto es **+0.85**. Actualizo cada celda una vez por escaneo y, si en el mismo escaneo hay un impacto en ella, ese impacto tiene prioridad.

Limito el acumulador entre **−3 y 3** para que las medidas nuevas puedan corregir el mapa aunque se hayan acumulado muchas lecturas. También espero a que el robot se mueva **15 cm** o gire **15°** antes de añadir otro escaneo. En la interfaz se ve el espacio libre en claro, los obstáculos en oscuro y las zonas desconocidas en gris.

### Exploración y giros

Para elegir por dónde seguir, pruebo **12 direcciones** con el láser. Descarto las que tienen poco espacio y doy más puntuación a los tramos largos que llevan a zonas por las que el robot ha pasado menos veces. Después giro hacia la dirección elegida y avanzo un tramo de hasta **0.90 m**.

Al principio el robot llegaba a chocar con una estantería porque estaba usando un sector equivocado como frente. Lo encontré al imprimir las distancias por sectores. Una vez corregido el ángulo del láser, el robot puede frenar cuando detecta un obstáculo a menos de **0.65 m** delante y girar hacia el lado con más sitio.

También añadí una comprobación por si se atasca. Si le estoy mandando avanzar y en **1.5 segundos** se mueve menos de **10 cm**, paro el avance y activo el mismo giro de recuperación. El bucle se regula con `Frequency.tick(10)`.
