# Antecedentes

## Asignación de las teclas para el movimiento del jugador
![](https://github.com/CretixHD/Proyecto-2-Taller-Progra/blob/main/wiki%20images/Key%20Bindings.png)

Por medio de la función ".bind" se asignan las flechas del teclado a cuatro funciones para cada movimiento en los ejes (x, y)
## Movimiento del jugador ejemplo arriba:
![](https://github.com/CretixHD/Proyecto-2-Taller-Progra/blob/main/wiki%20images/Movimiento%20Nave%20Arriba.png)
Por medio de la flecha hacia arriba, se incia esta función. Se configuran las variables de las coordenadas de la nave cada vez que se mueve. Se pregunta si la nave sigue dentro de la pantalla y se realiza el movimiento. Luego, se pregunta si la nave aún tiene vida, en caso de no tener se regresa al menú principal, si aún tiene vida, se comprueba si esta colisiona con alguno de los meteoritos presentes en la pantalla por medio de una comparación entre las coordenadas de la nave y las de los meteoritos. Caundo colisionan, se destruyen los meteoritos y la nave pierde una vida. Lo mismo se realiza con los otrso tres movimientos posibles para la nave.

## Banderas para registrar la existencia de los meteoritos y las direcciones de sus movimientos
![](https://github.com/CretixHD/Proyecto-2-Taller-Progra/blob/main/wiki%20images/Banderas_Meteoritos.png)
Por medio de cuatro banderas se comprueban el estado de las mismas para habilitar el movimiento de cada meteorito. También se define una bandera para conocer si la nave previamente había colisionado con un meteorito.
## Generación de coordenadas para los meteoritos
![](https://github.com/CretixHD/Proyecto-2-Taller-Progra/blob/main/wiki%20images/Generación%20de%20coords.png)
Por medio de esta función, llamada cada vez que el meteorita colisiona, se generan las coordenadas aleatorias para el movimiento progresivo de cada meteorito. En ellas se hace uso de la biblioteca random.
## Función para realizar el movimiento de cada meteorito
![](https://github.com/CretixHD/Proyecto-2-Taller-Progra/blob/main/wiki%20images/Meteoritos_Movimiento.png)
Por medio de las coordenadas generadas previamente, se comprueba la posición de el meteorito dentro de la pantalla, cada vez que este supera las coordenadas de los bordes, se hace un cambio en su bandera de dirección y se activa la función contraria por medio de un "else:" Esto sucede tanto para el eje "x" como para el eje "y". Cada vez que se realiza un cambio de dirección, se detecta como colisión y la función de sonido para cada meteorito es invocada.
### Función de los sonidos
![](https://github.com/CretixHD/Proyecto-2-Taller-Progra/blob/main/wiki%20images/Sonidos.png)
Se comprueba si el meteorito está cerca de algún borde y si lo está se produce el sonido respectivo por medio de la biblioteca "Pygame" y su ".mixer"

