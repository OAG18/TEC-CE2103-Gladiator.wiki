***
## Matriz:
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1556384925/codigo_matriz_estrucutra.png" width="400"/>
</p>

> Ver imagen en tamaño completo [aquí](https://camo.githubusercontent.com/12154374263413990b0059a5d3ceeeb20be2cc13/68747470733a2f2f7265732e636c6f7564696e6172792e636f6d2f6466696f6e716271652f696d6167652f75706c6f61642f76313535363338343932352f636f6469676f5f6d617472697a5f657374727563757472612e706e67)

Se crea una matriz de **nodos de tipo NodoMatriz**, que representa la zona de intimidación, y se utiliza a lo largo de toda la ejecución del programa. Su creación corresponde a la de **dos listas doblemente enlazadas** que se **relacionan en dos dimensiones** (horizontal y vertical), y que son recorridas iniciando desde la esquina superior izquierda. Es la encargada de **contener toda la carga lógica** de la simulación:
```
1. Colocar a los dos gladiadores.
2. Posicionar a las torres enemigas.
3. Calcular el pathfinding para ambas poblaciones (por medio de A* y Backtracking).
4. Infligir el daño de las torres enemigas a ambos gladiadores.
5. Determinar si los gladiadores pueden completar su trayectoria por la zona de intimidación, o si mueren antes de terminar el recorrido.
```

***

## Nodo Matriz:
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1556387025/codigo_nodo_matriz.png" width="400"/>
</p>

> Ver imagen en tamaño completo [aquí](https://camo.githubusercontent.com/899e05ff90ee295f74e11bc2c92538e90e63b874/68747470733a2f2f7265732e636c6f7564696e6172792e636f6d2f6466696f6e716271652f696d6167652f75706c6f61642f76313535363338373032352f636f6469676f5f6e6f646f5f6d617472697a2e706e67)

Se crean nodos para la matriz previamente explicada, según sea el tamaño requerido para la simulación (en este caso, **10x10**). Estos nodos son recorridos según sus posiciones horizontales y verticales. Contienen información sobre la presencia de **torres y gladiadores**, y son los puntos utilizados en los algoritmos de **pathfinding**. Son creados en el constructor de la **clase Matriz**, y por medio de este algoritmo, se relacionan unos con otros en sus atributos **NodoMatriz dirección**, punteros que representan las direcciones de memoria en las cuatro direcciones de desplazamiento (izquierda, derecha, arriba y abajo).

***

## Lista Enlazada:
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1556385601/codigo_lista_enlazada.png" width="400"/>
</p>

> Ver imagen en tamaño completo [aquí](https://camo.githubusercontent.com/753cf9713354d01e0305117c7a26ae070ac78e0e/68747470733a2f2f7265732e636c6f7564696e6172792e636f6d2f6466696f6e716271652f696d6167652f75706c6f61642f76313535363338353630312f636f6469676f5f6c697374615f656e6c617a6164612e706e67)

Se crean dos listas enlazadas que almacenan a las dos poblaciones de gladiadores en **objetos de tipo Nodo**. Su funcionamiento es el de una lista enlazada en **una dirección**, y se implementa con la finalidad de tener una estructura que pueda **crecer dinámicamente conforme crecen las poblaciones** de gladiadores con el paso de las generaciones. Contrario a las estructuras de datos predefinidas por C++, esta lista enlazada permite un aumento constante en el tamaño de la misma, reservando memoria según sea requerido, en **función de las bases de datos** que contienen la información de las poblaciones.
Sus principales funcionalidades son:
```
1. Representar dinámicamente el crecimiento de las poblaciones.
2. Mostrar las características de los gladiadores según sean solicitadas por el sistema.
3. Ofrecer los datos de las dos poblaciones al algoritmo genético para que este calcule el mejoramiento de las generaciones conforme se cruzan los individuos. 
```

***
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1554439121/Tec%20logo.png" width="200"/>
</p>

***