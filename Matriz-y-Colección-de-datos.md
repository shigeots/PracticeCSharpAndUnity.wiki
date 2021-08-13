# Matriz y Colección de datos
Cualquier Software independientemente del lenguaje en la cual la estemos desarrollando, requiere manipular un conjunto de datos. Una manera de manejar los datos similares de una manera es eficaz es almacenándolos en un matriz o colección.

Las matrices son muy útiles para crear y trabajar con un número fijo de objetos fuertemente tipados. Para obtener información sobre las matrices.

Las colecciones proporcionan una manera más flexible de trabajar con grupos de objetos. A diferencia de las matrices, el grupo de objetos con el que trabaja puede aumentar y reducirse de manera dinámica a medida que cambian las necesidades de la aplicación. Para algunas colecciones, puede asignar una clave a cualquier objeto que incluya en la colección para, de este modo, recuperar rápidamente el objeto con la clave.

Una colección es una clase, por lo que debe declarar una instancia de la clase para poder agregar elementos a dicha colección.

## Matriz (Array)
Matriz son una estructura que almacena una o más datos del mismo tipo. Puede declarar una matriz mediante la especificación del tipo de sus elementos. Si quiere que la matriz almacene elementos de cualquier tipo, puede especificar object como su tipo. Cada uno de estos elementos almacenados se identifica mediante un número al cual se llama índice. Así, para acceder al primer elemento del array habría que usar el índice cero, para el segundo el índice uno, para el tercero el índice dos, y así sucesivamente. La clase Array no se encuentra en el espacio de nombres System.Collections, pero puede considerarse como una colección.

### Estructura
```
tipoDeDato[] nombreDeMatriz = new tipoDeDato[cantidadDeElementos];
```
* **tipoDeDato**: El tipo de dato que desea almacenar en el matriz. Ejemplo int, string, float, una clase, etc.
* **nombreDeMatriz**: El nombre de matriz.
* **cantidadDeElementos**: Cantidad de elementos que va almacenar el matriz.

Podemos agregar información a un array de varias formas, esto dependiendo de la forma declarada.

Sintaxis
```C#
   // Declaración de una matriz(array) de tipo int sin especificar el tamaño de array.
   int[] array;
   array = new int[5] { 1, 3, 5, 7, 9 }

   // Declaración de una matriz(array) de tipo int especificando primero el tamaño de array.
   int[] array1 = new int[5];
   array = { 1, 3, 5, 7, 9 };

   // Declaración de una matriz(array) de tipo int especificando primero el tamaño de array y su contenido.
   int[] array2 = new int[5] { 1, 3, 5, 7, 9 };

   // Declaración de una matriz(array) de tipo int sin especificar el tamaño de array y su contenido.
   int[] array3 = new int[] { 1, 3, 5, 7, 9 };

   // Sintaxis alternativo.
   int[] array4 = { 1, 2, 3, 4, 5, 6 };
```

#### [Volver](https://github.com/shigeots/PracticeCSharpAndUnity/wiki)