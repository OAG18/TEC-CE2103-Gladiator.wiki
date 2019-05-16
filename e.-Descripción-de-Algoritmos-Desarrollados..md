***

## Matriz (int cantidadFilas, int cantidadColumnas):
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1556337781/codigo_matriz.png" width="800"/>
</p>

> Ver imagen en tamaño completo [aquí](
https://camo.githubusercontent.com/67231db2bd36a4f9f44f5be9cca40c7d0a1b369c/68747470733a2f2f7265732e636c6f7564696e6172792e636f6d2f6466696f6e716271652f696d6167652f75706c6f61642f76313535363333373738312f636f6469676f5f6d617472697a2e706e67)

Este algorimo es el constructor de la clase Matriz. Es la encargada de crear una matriz de **posiciones de tipo NodoMatriz**. Realiza recorridos **iterativos** para conseguir el tamaño necesario en ambas dimensiones (horizontal y vertical). Para luego poder recorrer los nodos en los **otros algoritmos** (A*, Backtracking, Colocación de torres), a la hora de ir creando estas posiciones, se les asigna una posición arriba, abajo, derecha e izquierda, que por defecto son iguales a un **nullptr**, debido a que esta memoria no ha sido asignada. Al ir avanzando la ejecución de la función, estas **posiciones se van completando** según la estructura requerida por la matriz.
La finalidad es crear una matriz que **desde cualquier punto se pueda acceder a su direcciones** superiores y laterales, que son **espacios de memoria** que contienen toda la información requerida para la evaluación del resto de la lógica del sistema.

***

## mostrarMatriz ():
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1556339307/codigo_mostrarmatriz.png" width="800"/>
</p>

> Ver imagen en tamaño completo [aquí](https://camo.githubusercontent.com/30fcb41a7567f0bdbecc6652fe16e01381d5bf79/68747470733a2f2f7265732e636c6f7564696e6172792e636f6d2f6466696f6e716271652f696d6167652f75706c6f61642f76313535363333393330372f636f6469676f5f6d6f73747261726d617472697a2e706e67)

Este algoritmo es un método perteneciente a la **clase Matriz**. Su finalidad es recorrer la matriz, por medio de sus posiciones **reservadas en memoria** que representan sus nodos, y mostrar la **característica deseada por el usuario**, en una representación gráfica imprimida **en la consola**. Al cambiar el argumento solicitado al NodoPosicion en el **cout** se pueden mostrar distintos atributos, como la presencia de torres enemigas, la distancia desde ese punto para salir de la matriz, o la posición actual de los gladiadores.

## calculoDistancia (int cantidadFilas, int cantidadColumnas):
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1556340528/codigo_de_calculo_de_distancia.png" width="800"/>
</p>

> Ver imagen en tamaño completo [aquí](https://camo.githubusercontent.com/e42025552e00ba785139ff495642d1911116ff9d/68747470733a2f2f7265732e636c6f7564696e6172792e636f6d2f6466696f6e716271652f696d6167652f75706c6f61642f76313535363334303532382f636f6469676f5f64655f63616c63756c6f5f64655f64697374616e6369612e706e67)

Este algoritmo es un método perteneciente a la **clase Matriz**. Calcula la **distancia** desde el punto seleccionado (por medio de la fila y columna recibidas por parámetro) **hasta la salida** de la matriz de juego. Se evalúa la dimensión horizontal y vertical con la utilización de **dos ciclos for** que suman un uno por cada NodoMatriz que aparezcan en cada una de las direccciones. Finalmente, se aplica un valor absoluto de ese resultado numérico restado por un 18 (el peor caso, es decir, la mayor distancia que puede tener un nodo de la salida), para que se obtengan los valores en el orden esperado, y no invertidos debido al cálculo desde el punto inicial. Este algoritmo se utiliza en el **algoritmo de Pathfinding A***.

## Funcionamiento del manejador de archivos:
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1556342790/codigo_de_manejador_archivos.png" width="400"/>
</p>

> Ver imagen en tamaño completo [aquí](https://camo.githubusercontent.com/ba48747d315643d34c21c42c5a666d1f455fe20d/68747470733a2f2f7265732e636c6f7564696e6172792e636f6d2f6466696f6e716271652f696d6167652f75706c6f61642f76313535363334323739302f636f6469676f5f64655f6d616e656a61646f725f6172636869766f732e706e67)

Estos son varios algoritmos pertenecientes a la **clase ManejadorArchivos**. Esta clase se encarga de la **creación de archivos .txt** que funcionan como bases de datos para **guardar la información** de las dos poblaciones de gladiadores. La finalidad de estas bases de datos es almacenar y representar por cada iteración el **comportamiento y estadísticas genéticas** pertenecientes a **cada generación** de estas poblaciones. La principal utilidad es **graficar** al final de la simulación el mejoramiento genético de las características, desde que se generó la población inicial, **hasta que se cumplió con el objetivo** (salir de la zona de intimidación). En cuanto a funcionamiento, el constructor recibe como parámetro el nombre del archivo a crear dentro del módulo de bases de datos del proyecto, además de agregarle la terminación del documento de texto. Luego, se verifica que el archivo no exista, por medio del método **verificarExistenciaArchivo**. De no existir, se procede a crear el txt con el nombre contenido en el atributo ruta, con una estructura **"../recursos/basesDeDatos/nombreDelArchivo.txt"**. Finalmente, si se quiere escribir en esta base de datos, se llama al método **escribirEnArchivo**, que recibe por parámetro el mensaje, y luego de abrir el archivo solicitado con el atributo ruta, lo **agrega en la última línea**.


## Algoritmo Genético
Los Algoritmos Genéticos (AGs) son métodos adaptativos que pueden usarse para resolver problemas de búsqueda y optimización. Están basados en el proceso genético de los organismos vivos. ... En la naturaleza los individuos de una población compiten entre si en la búsqueda de recursos tales como comida, agua y refugio.
Este algoritmo toma cada atributo del gladiador 1  y el gladiador 2, el mismo atributo, luego se convierte a binario como un string, después de la conversión  se toma del numero mas grande la mitad y esa cantidad del otro numero, asi con una función de tomar la misma posición de el string y uniéndolos, así crea un numero nuevo,después se vuelve a convertir en numero decimal, esto se sucede con cada atributo.
Toma cada atributo se toma y se convierte a numero binario para tomarlo como genes, esto se compara a ver cual es más grande y se toma la mitad de el, luego se compara con el tamaño del otro para no indexar afuera del string, esto por medio de un for se intercalan las posiciones así generando un nuevo numero binario que serian los genes nuevos del hijo  esto se vuelve a convertir a base decimal, asignandose al atributo que se calculo y asi interativamente se generan todos los hijos nuevos con los mejores gladiadores.


![](https://github.com/OscarAraya18/GladiatorCE2103/blob/master/Genetico_1.png)
![](https://github.com/OscarAraya18/GladiatorCE2103/blob/master/Genetico_2.png)
![](https://github.com/OscarAraya18/GladiatorCE2103/blob/master/Genetico_3.png)
![](https://github.com/OscarAraya18/GladiatorCE2103/blob/master/Genetico_4.png)
![](https://github.com/OscarAraya18/GladiatorCE2103/blob/master/Genetico_5.png)
![](https://github.com/OscarAraya18/GladiatorCE2103/blob/master/Genetico_6.png)



## Algoritmo Backtracking
Este algoritmo se encarga de encontrar la ruta mas corta vorazmente, tomando como principio siempre a la derecha luego abajo y posteriormente las diagonales derecha y izquierda en este orden.
En nuestro proyecto se implementa recursivamente revisando con condicionales la disponibilidad de espacios libres en el orden ya mencionado, para el caso de devolverse el algoritmo llena el espacio sin solución con un indentificador de bloqueo de paso para no en ciclarse en ese lugar sin ruta, de esta manera siempre se intenta encontrar la ruta, al final de la recursividad se retorna un vector con las posiciones por las que el algoritmo encontró la ruta para el gladiador de la segunda población.


## aStarSearch():
Algoritmo encargado de calcular la ruta a seguir por los gladiadores, basado en los conceptos de Pathfinding A*.
Es un algoritmo que se recorre a si mismo hasta encontrar una ruta posible, o determinar que no hay un camino a seguir para llegar a la salida. Primero, se toma la posición inicial y se agrega a una lista cerrada de posiciones, desde la cual se evalúan sus posiciones adyacentes en las 8 direcciones (N, S, E, O, NO, NE, SE, SO) para ver si tienen obstáculos o si ya se han considerado. Cada celda de la matriz a la cual se quiere mover tiene un valor G (cambiante, se determina desde la posición actual) y un valor H (constante, definido por la distancia entre ese punto y la salida). El A* considera que posición supone un menor costo de F (suma de G y H), y se mueve hasta ahí. Luego, en la nueva posición se considera si la ruta se puede mejorar desde alguna de las otras 8 direcciones posibles, y en caso de ser así, se hace un recalculo de la ruta tomando en cuenta el estado padre (desde el nodo que se vino) de la posición idónea. El algoritmo finaliza si se consigue llegar a la celda final en la lista abierta, es decir, que se puede mover desde el estado actual hasta la salida de la zona de intimidación. La ruta es retornada tomando desde el punto final, recorriendo toda su generación de estados padre, hasta llegar al punto de salida.
Se implementa en el cálculo de la ruta a seguir por los gladiadores de la población 1 dentro de la zona de intimidación. Se le ingresa por medio del constructor de su clase correspondiente la matrizJuego con las torres previamente colocadas, y retorna la mejor ruta en función de la cantidad de movimientos que se deban realizar. 
Este algoritmo también es utilizado en el método que coloca las torres en la matriz. Es el encargado de validar que las posibles torres colocadas dejen al menos una ruta para los gladiadores.

## Algoritmo quicksort
Algoritmo de búsqueda que se utiliza para el ordenamiento del vector de los gladiadores para el uso del funcionamiento del algoritmo genético.
El ordenamiento rápido (quicksort en inglés) es un algoritmo basado en la técnica de divide y vencerás, que permite, en promedio, ordenar n elementos en un tiempo proporcional a n log n. Esta es la técnica de ordenamiento más rápida conocida. Fue desarrollada por C. Antony R. Hoare en 1960. El algoritmo original es recursivo, pero se utilizan versiones iterativas para mejorar su rendimiento (los algoritmos recursivos son en general más lentos que los iterativos, y consumen más recursos).

***
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1554439121/Tec%20logo.png" width="200"/>
</p>

***