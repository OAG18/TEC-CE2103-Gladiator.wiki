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

### Historia de usuario 1:
```
a. Se crea una tabla en la interfaz por cada población de gladiadores.
b. Se envía del servidor la información de cada gladiador que va a entrar a la zona de intimidación.
c. Se muestra en las tablas de la interfaz estas características.
d. Se muestra el tiempo que tardaron los algoritmos de pathfinding en calcular la ruta para salir de la zona de intimidación.
```

### Historia de usuario 2:
```
a. Se calcula, dependiendo del algoritmo de pathfinding que le corresponda a cada población de gladiadores, la mejor ruta para salir de la zona de intimidación.
b. Se envía esta información de las rutas al cliente, donde la interfaz dibujará el movimiento.
c. Se mueven los personajes que representan a los gladiadores dependiendo de las posiciones recibidas del servidor.
d. Se representa si uno de los personajes muere antes de lograr salir de la zona de intimidación, por medio de una animación característica.
```

### Historia de usuario 3:
```
a. Se genera un ID aleatorio para cada gladiador de las poblaciones.
b. Se otorga un nombre aleatorio (definido dentro de un diccionario) a cada gladiador de las poblaciones.
c. Se calcula la probabilidad de supervivencia (función de Fitness) en base a las otras características de cada gladiador.
d. Se hace un cálculo estimado, en base a criterios estadísticos, de la cantidad de generaciones que faltan para lograr la supervivencia de la población en la zona de intimidación.
e. Se otorga un valor aleatorio (dentro de unos parámetros establecidos) de inteligencia emocional, condición física, fuerza del tronco superior, fuerza del tronco inferior y resistencia.
```

### Historia de usuario 4:
```
a. Se infringe daño por cada paso que de el gladiador dentro del alcance del ataque de las torres enemigas.
b. Se evalúa en cada posición de la matriz de juego que recorren los gladiadores si su resistencia es mayor a cero, es decir, que sigan con vida.
c. Se evalúa que el gladiador consiga llegar al final de la zona de intimidación.
```

### Historia de usuario 5:
```
a. Se lleva un contador que determine en que iteración se debe realizar el movimiento de las torres por la zona de intimidación.
b. Se deben recorrer todas las posiciones para determinar en cual existe una torre enemiga que debe ser movida.
c. Se les indica a las torres enemigas encontradas que deben moverse una posición en cualquier dirección.
d. Se evalúa que el movimiento que realicen las torres dejen al menos una posible ruta para que los gladiadores puedan salir de la matriz de juego.
d. Se debe realizar un movimiento en una dirección por cada una de las torres cada vez que los gladiadores realicen un paso dentro de la zona de intimidación.
```

### Historia de usuario 6:
```
a. Se define que cada tipo de torre enemiga tenga un alcance y una magnitud de daño determinada.
b. Se evalúa que al caminar los gladiadores estén dentro del alcance de las torres adyacentes de la matriz.
c. Se infringe daño al gladiador en caso de estar dentro del alcance de las torres enemigas.
```

### Historia de usuario 7:
```
a. Se colocan tres torres enemigas por cada intento de cruzar la zona de intimidación.
b. Se evalúa que las torres que se coloquen en la matriz lógica dejen al menos una posible ruta para que los gladiadores puedan salir del tablero de juego.
c. Se especifica a los nodos de la matriz que ahora contienen un objeto de tipo torre, para que se pueda considerar el daño que los gladiadores sufren al caminar dentro del alcance de ataque.
```

### Historia de usuario 8:
```
a. Se define el tipo de cada torre que se crea en las distintas iteraciones de la simulación.
b. Se define el comportamiento de cada tipo de torre, ya que cada una tiene un alcance y cantidad de daño diferente.
```

### Historia de usuario 9:
```
a. Se programa para que el movimiento de los jugadores inicie en la esquina superior izquierda de la matriz de juego.
b. Se programan a los algoritmos de pathfinding para que consideren el punto final como la esquina inferior derecha.
b. Se representa esta zona inicial y zona final en la interfaz del cliente, como una cuadrícula diferenciada de las demás.
```

### Historia de usuario 10:
```
a. Se elige al mejor gladiador de cada población, en base a un criterio que tome en cuenta las características y los atributos de los gladiadores.
b. Se envía la información del gladiador elegido a los algoritmos de pathfinding para que sea con estos con los que se calculen las rutas en la matriz.
```

### Historia de usuario 11:
```
a. Se almacena la información de las poblaciones en distintas bases de datos .txt para luego ser leídas por el algoritmo de mejoramiento genético.
b. Se considera a la población contenida en las bases de datos como la población inicial sobre la cual será aplicado el algoritmo genético.
c. Se calcula la función de Fitness para todos los miembros de la población inicial de gladiadores (en base a criterios y factores definidos por el equipo de trabajo).
d. Se cruzan parejas de gladiadores para generar descendencia, tomando en cuenta solo a los mejores individuos de cada población.
e. Se le aplica mutación y recombinación a la descendencia previamente generada.
f. Se introduce esta descendencia en la población de gladiadores.
e. Se evalúa si la población ya consigue cumplir con el objetivo. De ser así, el algoritmo genético termina. De no conseguirlo, se vuelve a aplicar el algoritmo genético en la siguiente iteración de la simulación.
```

### Historia de usuario 12:
```
a. Se generan dos .txt que sirven como una base de datos para almacenar a los pobladores de las dos generaciones.
b. Se completan los dos .txt con la información de la población inicial, que es generada aleatoriamente.
c. Se manejan los dos .txt de manera diferenciada, aplicando los algoritmos de pathfinding que correspondan a cada población.
```

### Historia de usuario 13:
```
a. Se representa de manera gráfica la matriz lógica del servidor. Esto se hace por medio de un ciclo for que dibuja los cuadros del tablero.
b. Se dividen los cuadros del tablero para que el jugador pueda diferenciar bien la posición en la que se encuentran los gladiadores.
```

### Historia de usuario 14:
```
a. Se programan los algoritmos de pathfinding (A* y Backtracking).
b. Se le otorga un algoritmo de pathfinding a cada una de las poblaciones de gladiadores.
c. Se calcula la ruta más óptima para salir de la zona de intimidación por cada iteración de la simulación.
```

### Historia de usuario 15:
```
a. Se programa una matriz del tamaño solicitado en la especificación del proyecto (10x10) de objetos de tipo nodo.
b. Se colocan torres enemigas en los objetos de tipo nodo que conforman a la matriz.
c. Se colocan a los gladiadores en los objetos de tipo nodo que conforman la matriz.
```

### Historia de usuario 16:
```
a. Se colocan imágenes alusivas a la Antigua Roma dentro de la interfaz gráfica del cliente.
b. Se coloca música de fondo alusiva a la Antigua Roma dentro de la interfaz gráfica del cliente.
```

### Historia de usuario 17:
```
a. Se envía la información de cada generación que ha sido enviada dentro de la zona de intimidación al cliente, para que este pueda graficar los datos.
b. Se coloca en la interfaz un gráfico de función Fitness vs número de generación.
c. Se coloca un punto en el gráfico por cada generación según su puntaje de función Fitness.
d. Se unen estos puntos para representar la gráfica del avance en las características de las poblaciones de los gladiadores.
```

***

## Diagrama de criticalidad y secuencia:
![Criticalidad y secuencia](https://github.com/OscarAraya18/GladiatorCE2103/blob/master/Diagrama%20en%20blanco.png)

***
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1554439121/Tec%20logo.png" width="200"/>
</p>

***
