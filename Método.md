# Método
Un método es un bloque de código que contiene una serie de instrucciones.

La estructura de un método inicia primero con un modificador de acceso(Ej: public o private), de segundo el tipo de valor que va retornar o void, después el nombre del método, luego el parámetro y finalmente el bloque de código que va ejecutar el método (algoritmo la lógica del método).

```c#
//Método sin parámetro
public void PrintHello()
{
   Debug.Log("Hello");
}

//Método con parámetro
public void PrintSomething(string something)
{
   Debug.Log(something);
}
```

#### [Volver](https://github.com/shigeots/PracticeCSharpAndUnity/wiki)