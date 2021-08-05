# Variable
Es un dato que se aloja en la memoria para poder utilizarlo en el software o videojuego. Como el nombre indica variable es un dato que pueden variar durante la ejecución del software o videojuego.

Para poder utilizar una variable primero se debe declara o inicializar, es importante que el valor asignado sea compatible con el tipo de variable.

Por ejemplo, si declaramos una variable de tipo numérico, esta no puede contener una cadena de caracteres.

La sintaxis de una declaración de una variable es: (tipo_variable) (nombre_variable).

Por ejemplo:

```C#
int number;
```

## Reglas para el nombre de una variable

* Los nombres de las variables no pueden comenzar por números, pero si puede formar parte del nombre.
```C#
int 2number;   //Incorrecto
string 2PlayerName;   //Incorrecto
int number2;   //Correcto
string playerName2;   //Correcto
```
* El nombre de una variable no puede tener espacios.
```C#
int number 2;   //Incorrecto
string player name;   //Incorrecto
int number2;   //Correcto
string playerName;   //Correcto
```
* El nombre de la variable no puede estar formado por operadores como +, -, !, etc.
```C#
//Incorrecto
int number1+number2;
string player-name;
string playerName!;

//Correcto
string player_name;
int _number;
```
* No puede haber dos variables que se llamen igual, aunque sean de distintos tipos, en el mismo ámbito.
```C#
//Incorrecto
int variable;
string variable;

//Correcto
int variable1;
string variable2;
```
* No pueden tener el nombre de palabras reservadas.
```C#
//Incorrecto
int if;
string for;
int int;
string string;
```
> Las palabras reservadas son palabras especiales de un leguaje de programación especifico la cual se utiliza para cierta finalidad y el programador no lo puede utilizar para el nombre de una variable y clase. [Palabras reservadas](https://github.com/shigeots/PracticeC-AndUnity/wiki/Palabras-reservadas)

* C# es “case sensitive”, es decir, que diferencia entre mayúsculas y minúsculas. A es distinto que a.
```C#
//Correcto
int number;
int Number;
string name;
string Name;
```

### [Volver](https://github.com/shigeots/PracticeC-AndUnity/wiki)
