***

## Historias de usuario:

| Historia de usuario | Descripción|
| --- | --- |
| 1 | Yo como jugador quiero que se muestre en pantalla los atributos de los gladiadores, y el tiempo que tardó el sistema en encontrar la ruta. |
| 2 | Yo como jugador quiero que los gladiadores simulen un movimiento automático por el tablero, según su método de pathfinding (A* o Backtracking). |
| 3 | Yo como jugador quiero que los gladiadores tengan atributos otorgados por el sistema: ID, nombre, probabilidad de supervivencia, generaciones esperadas para lograr la supervivencia, inteligencia emocional, condición física, fuerza en el tronco inferior, fuerza en el tronco superior y resistencia. |
| 4 | Yo como jugador quiero que el juego termine cuando un gladiador logre cruzar el tablero de simulación sin morir en el desplazamiento. |
| 5 | Yo como jugador quiero que cada tres iteraciones (intentos con nuevos gladiadores), las torres se muevan una posición aleatoria en alguna dirección adyacente por cada paso que de el gladiador en la matriz. |
| 6 | Yo como jugador quiero que las torres enemigas hagan daño a los gladiadores según un rango determinado. |
| 7 | Yo como jugador quiero que se coloquen tres torres enemigas por cada iteración o intento que tengan los gladiadores por cruzar la zona de intimidación. |
| 8 | Yo como jugador quiero que existan tres tipos distintos de torres enemigas: flechas sencillas, flechas con fuego y flechas explosivas. |
| 9 | Yo como jugador quiero que la simulación inicie en la esquina superior izquierda, y la salida de la zona de intimidación se ubique en la esquina inferior derecha. |
| 10 | Yo como jugador quiero que sea el mejor gladiador de cada población el que intente cruzar la matriz de la zona de intimidación. |
| 11 | Yo como jugador quiero que las poblaciones se vayan mejorando por medio de un algoritmo genético, que aumente las probabilidades de supervivencia de los gladiadores en la zona de intimidación. |
| 12 | Yo como jugador quiero que existan dos civilizaciones de gladiadores, y que cada una evolucione de manera independiente. |
| 13 | Yo como jugador quiero que la simulación se realice en un tablero que represente la zona de intimidación. |
| 14 | Yo como jugador quiero que los gladiadores calculen la mejor ruta según su algoritmo de pathfinding definido, e intenten cruzar la zona de intimidación. |
| 15 | Yo como jugador quiero que la simulación cuente con una zona de intimidación en forma de matriz, que cuente con torres enemigas, una entrada y una salida. |
| 16 | Yo como jugador quiero que el juego tenga una ambientación de la Antigua Roma. |
| 17 | Yo como jugador quiero que al finalizar la partida se muestre un gráfico que represente el avance genético con el paso de las generaciones en las poblaciones de gladiadores. |

***

## Descomposición de cada historia de usuario en tareas:

### Historia de Usuario 1:
```
a. Se crea una tabla en la interfaz por cada población de gladiadores.
b. Se envía del servidor la información de cada gladiador que va a entrar a la zona de intimidación.
c. Se muestra en las tablas de la interfaz estas características.
d. Se muestra el tiempo que tardaron los algoritmos de pathfinding en calcular la ruta para salir de la zona de intimidación.
```

### Historia de Usuario 2:
```
a. Se calcula, dependiendo del algoritmo de pathfinding que le corresponda a cada población de gladiadores, la mejor ruta para salir de la zona de intimidación.
b. Se envía esta información de las rutas al cliente, donde la interfaz dibujará el movimiento.
c. Se mueven los personajes que representan a los gladiadores dependiendo de las posiciones recibidas del servidor.
d. Se representa si uno de los personajes muere antes de lograr salir de la zona de intimidación, por medio de una animación característica.
```

### Historia de Usuario 3:
```
a. Se genera un ID aleatorio para cada gladiador de las poblaciones.
b. Se otorga un nombre aleatorio (definido dentro de un diccionario) a cada gladiador de las poblaciones.
c. Se calcula la probabilidad de supervivencia (función de Fitness) en base a las otras características de cada gladiador.
d. Se hace un cálculo estimado, en base a criterios estadísticos, de la cantidad de generaciones que faltan para lograr la supervivencia de la población en la zona de intimidación.
e. Se otorga un valor aleatorio (dentro de unos parámetros establecidos) de inteligencia emocional, condición física, fuerza del tronco superior, fuerza del tronco inferior y resistencia.
```