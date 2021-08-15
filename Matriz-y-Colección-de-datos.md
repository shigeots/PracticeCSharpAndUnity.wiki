# Matriz y Colección de datos
Cualquier Software independientemente del lenguaje en la cual la estemos desarrollando, requiere manipular un conjunto de datos. Una manera de manejar los datos similares de una manera es eficaz es almacenándolos en un matriz o colección.

Las matrices son muy útiles para crear y trabajar con un número fijo de objetos fuertemente tipados. Para obtener información sobre las matrices.

Las colecciones proporcionan una manera más flexible de trabajar con grupos de objetos. A diferencia de las matrices, el grupo de objetos con el que trabaja puede aumentar y reducirse de manera dinámica a medida que cambian las necesidades de la aplicación. Para algunas colecciones, puede asignar una clave a cualquier objeto que incluya en la colección para, de este modo, recuperar rápidamente el objeto con la clave.

Una colección es una clase, por lo que debe declarar una instancia de la clase para poder agregar elementos a dicha colección.

## Matriz (Array)
Matriz son una estructura que almacena una o más datos del mismo tipo. Puede declarar una matriz mediante la especificación del tipo de sus elementos. Si quiere que la matriz almacene elementos de cualquier tipo, puede especificar object como su tipo. Cada uno de estos elementos almacenados se identifica mediante un número al cual se llama índice. Así, para acceder al primer elemento del array habría que usar el índice cero, para el segundo el índice uno, para el tercero el índice dos, y así sucesivamente. La clase Array no se encuentra en el espacio de nombres System.Collections, pero puede considerarse como una colección.

Una matriz puede ser indefinido el tamaño pero al especificar el tamaño esta utilizando menos recursos en la memoria. Una vez asignado el tamaño no se puede cambiarlo.

### Estructura
```
tipoDeDato[] nombreDeMatriz = new tipoDeDato[cantidadDeElementos];
```
* **tipoDeDato**: El tipo de dato que desea almacenar en el matriz. Ejemplo int, string, float, una clase, etc.
* **nombreDeMatriz**: El nombre de matriz.
* **cantidadDeElementos**: Cantidad de elementos que va almacenar el matriz.

### Declaración e inicialización de una matriz

Podemos agregar información a un matriz (array) de varias formas, esto dependiendo de la forma declarada.

Sintaxis
```C#
    // Declaración de una matriz(array) de tipo int
    //después asignando el tamaño de matriz y contenido.
    int[] array1;
    array1 = new int[5] { 1, 3, 5, 7, 9 }

    // Inicializando una matriz(array) de tipo int especificando el tamaño de array y su contenido.
    int[] array2 = new int[5] { 1, 3, 5, 7, 9 };

    // Inicializando de una matriz(array) de tipo int con su contenido pero sin especificar el tamaño.
    int[] array3 = new int[] { 1, 3, 5, 7, 9 };

    // Sintaxis alternativo.
    int[] array4 = { 1, 2, 3, 4, 5, 6 };
```

### Acceso al elemento de una matriz
Se puede acceder el elemento especifico de una matriz a través de la posición (numero de índice).

Sintaxis
```C#
    int[] numbers = new int[5] { 1, 3, 5, 7, 9 };
   
    int number1 = array[0]; //almacenamos en la variable number1 valor del elemento de posición 0, valor 1
    int number2 = array[3]; //almacenamos en la variable number2 valor del elemento de posición 3, valor 7
```

### Reasignar el valor del elemento de una matriz
Se puede cambiar el valor de un dato del elemento especifico de una matriz igualmente a través de la posición (numero de índice).

Sintaxis
```C#
    int[] numbers = new int[5] { 1, 3, 5, 7, 9 };
   
    array[0] = 10; //el elemento de la posición 0 se cambio de valor 1 a 10
    array[3] = 20; //el elemento de la posición 3 se cambio de valor 7 a 20
```

### Longitud de matriz de C#
La propiedad Length de una matriz de C # se puede utilizar para obtener el número de elementos de una matriz en particular.

Sintaxis
```C#
    int[] numbers = new int[5] { 1, 3, 5, 7, 9 };
    int numberOfElements = numbers.Length; //asigna al variable numberOfElements el valor de la cantidad de elementos de la matriz numbers
```

### Recorrer todos los elementos
Se podrá recorrer todos los elementos de un matriz utilizando Loop (Bucle). Los bucles que se podrá utilizar son los siguientes:
* for
* foreach
* while
* do while

Sintaxis de **for**
```C#
    int[] numbers = new int[5] { 1, 3, 5, 7, 9 };
  
    //recorrerá la colección mientras que cumpla con la condición
    //condición: mientras la variable i sea menor a cantidad de elemento del matriz numbers 
    for(int i = 0; i < numbers.Length; i++)
    {
        //imprimir en la consola el valor del dato del posición del elemento especifico del matriz numbers
        Debug.Log(numbers[i].ToString());
    }
```

Sintaxis de **foreach**
```C#
    int[] numbers = new int[5] { 1, 3, 5, 7, 9 };
  
    //recorrerá cada elemento del matriz
    foreach(var number in numbers)
    {
        //imprimir en la consola el valor del dato tipo var number
        Debug.Log(number.ToString());
    }
```

Sintaxis de **while**
```C#
    int[] numbers = new int[5] { 1, 3, 5, 7, 9 };
  
    int position = 0;

    while (position < numbers.Length)
    {
        Debug.Log(numbers[position]);
        position ++;
    }
```

Sintaxis de **do while**
```C#
    int[] numbers = new int[5] { 1, 3, 5, 7, 9 };
  
    int position = 0;

    do
    {
        Debug.Log(numbers[position]);
        position ++;
    }
    while (position < numbers.Length);
```

>Para recorredor todos los elementos de una matriz utilizando bucle se recomienda utilizar el for o foreach.

#### [Volver](https://github.com/shigeots/PracticeCSharpAndUnity/wiki)