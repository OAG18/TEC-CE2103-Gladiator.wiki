***

## Matriz(int cantidadFilas, int cantidadColumnas):
<p align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1556337781/codigo_matriz.png" width="800"/>
</p>

Esta función es el constructor de la clase Matriz. Es la encargada de crear una matriz de **posiciones de tipo NodoMatriz**. Realiza recorridos **iterativos** para conseguir el tamaño necesario en ambas dimensiones (horizontal y vertical). Para luego poder recorrer los nodos en los **otros algoritmos** (A*, Backtracking, Colocación de torres), a la hora de ir creando estas posiciones, se les asigna una posición arriba, abajo, derecha e izquierda, que por defecto son iguales a un **nullptr**, debido a que esta memoria no ha sido asignada. Al ir avanzando la ejecución de la función, estas **posiciones se van completando** según la estructura requerida por la matriz.
La finalidad es crear una matriz que **desde cualquier punto se pueda acceder a su direcciones** superiores y laterales, que son **espacios de memoria** que contienen toda la información requerida para la evaluación del resto de la lógica del sistema.
