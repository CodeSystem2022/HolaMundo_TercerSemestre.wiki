# Java: Semana 2

## Argumentos variables:

Los argumentos variables, introducidos en Java 5, se refieren a una característica que permite pasar un número variable de argumentos a un método. Así por ejemplo, en lugar de especificar cada argumento individualmente, se utiliza el tipo de datos seguido de tres puntos (...) para indicar que se pueden pasar múltiples argumentos de ese tipo. Los argumentos variables se tratan como un array en el método, lo que permite trabajar con ellos de manera conveniente.

## Manejo de Enumeraciones (enum):
Un enum en Java es un tipo de datos especial que define un conjunto fijo de constantes nombradas. Las enumeraciones se utilizan para representar un conjunto limitado de opciones o valores que pueden tener una propiedad. Los valores dentro de una enumeración se definen como constantes y se acceden a ellos utilizando el nombre de la enumeración seguido del valor deseado.

## Pruebas de enum, con la creación de enum Continentes:
Para realizar pruebas con enumeraciones, se puede crear una nueva enumeración llamada Continentes que represente los diferentes continentes del mundo:

## Manejo de bloques de código:
En Java, un bloque de código es una sección de código delimitada por llaves {}. Los bloques de código se utilizan para agrupar declaraciones y controlar el alcance de las variables. Pueden contener cualquier número de declaraciones y se pueden anidar unos dentro de otros.

El ejemplo de la clase se puede analizar de la siguiente manera de acuerdo con los conceptos mencionados:
 
### Clase Persona:

La clase Persona tiene un constructor sin argumentos que se ejecuta cuando se crea una instancia de la clase.
Contiene un bloque de inicialización estático (static), que se ejecuta una vez cuando se carga la clase. Incrementa el contador de personas.
También tiene un bloque de inicialización no estático, que se ejecuta cada vez que se crea una instancia de la clase. Establece el idPersona utilizando el contador de personas y luego incrementa el contador.
La clase tiene un método getIdPersona() para obtener el valor de idPersona.
Sobrescribe el método toString() para proporcionar una representación de cadena de la instancia de la clase.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/semana2/BloquesInicializacion/src/domain/Persona.java)

### Clase TestBloqueInicializacion:

Contiene el método main() donde se crean dos instancias de la clase Persona y se imprime la información de cada una.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/semana2/BloquesInicializacion/src/test/TestBloqueInicializacion.java)

### Enumeración Continentes:

Define una enumeración que representa diferentes continentes.
Cada constante de la enumeración tiene un número de países y una cantidad de habitantes asociados.
La enumeración tiene un constructor que toma estos valores y los asigna a los campos correspondientes.
Proporciona métodos para obtener los valores de los campos (getPaises() y getHabitantes()).

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/semana2/Continentes.java)

### Enumeración Dias:

Define una enumeración que representa los días de la semana.
Enumera los siete días de la semana como constantes.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/semana2/Dias.java)

### Clase TestArgumentosVariables:

Contiene el método main() donde se realizan pruebas con argumentos variables.
Llama al método imprimirNumeros() varias veces, pasando diferentes conjuntos de números como argumentos.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/semana2/TestArgumentosVariables.java)

### Clase TestEnumeeraciones:

Contiene el método main() donde se realizan pruebas con enumeraciones.
Imprime información sobre la enumeración Continentes y utiliza el método getPaises() y getHabitantes() para obtener los valores asociados a la constante AMERICA.
Llama al método indicarDiaSemana() pasando diferentes constantes de la enumeración Dias para mostrar qué día de la semana es.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/semana2/TestEnumeeraciones.java)








