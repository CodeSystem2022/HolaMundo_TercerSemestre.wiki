# Java: Semana 5

## Conversión de objetos (Casting):

La conversión de objetos, también conocida como casting, se refiere al proceso de cambiar el tipo de un objeto a otro tipo compatible. En la programación orientada a objetos, esto se utiliza para permitir que un objeto sea tratado como otro tipo de objeto.

El casting se puede dividir en dos tipos: casting implícito y casting explícito.

- Casting implícito: Ocurre cuando se convierte un objeto a un tipo de objeto más general o compatible sin necesidad de una declaración explícita. Por ejemplo, si tenemos una clase "Perro" que hereda de la clase "Animal", podemos hacer un casting implícito de un objeto de tipo "Perro" a un objeto de tipo "Animal".

- Casting explícito: Es cuando se requiere una declaración explícita para convertir un objeto a un tipo más específico o menos compatible. Por ejemplo, si tenemos un objeto de tipo "Animal" y queremos tratarlo como un objeto de tipo "Perro", debemos realizar un casting explícito.

El casting de objetos debe realizarse con precaución para evitar errores de tiempo de ejecución, ya que una conversión incorrecta puede generar excepciones.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Java/Semana5)

## Downcasting y Upcasting:

El downcasting y el upcasting son términos utilizados para describir los tipos de casting en la jerarquía de clases.

- Upcasting: Es el proceso de convertir un objeto a un tipo más general o menos específico en la jerarquía de clases. Por ejemplo, si tenemos una clase "Perro" que hereda de la clase "Animal", podemos realizar un upcasting al tratar un objeto de tipo "Perro" como un objeto de tipo "Animal". Esto es válido debido a la relación de herencia, ya que un "Perro" es también un "Animal".

- Downcasting: Es el proceso de convertir un objeto a un tipo más específico o más concreto en la jerarquía de clases. Requiere una declaración explícita y solo es válido si el objeto en cuestión es una instancia del tipo de objeto al que se está intentando convertir. Por ejemplo, si tenemos un objeto de tipo "Animal" y queremos tratarlo como un objeto de tipo "Perro", debemos realizar un downcasting explícito y verificar si el objeto es realmente una instancia de la clase "Perro" antes de hacerlo.

Es importante tener en cuenta que el downcasting puede generar excepciones si se intenta convertir un objeto a un tipo incorrecto.
### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana5/TestConversionObjetos.java)

## Creamos la clase Object:

En muchos lenguajes de programación orientados a objetos, incluyendo Java, se proporciona una clase base llamada "Object". Esta clase es la raíz de la jerarquía de clases y se utiliza como base para todas las demás clases.

La clase "Object" generalmente proporciona métodos y funcionalidades comunes a todos los objetos, como métodos para comparar objetos, obtener el código hash del objeto, convertir el objeto a una cadena, etc.

En Java, por ejemplo, todas las clases se consideran subclases de la clase "Object" de forma implícita, incluso si no se especifica explícitamente la herencia de la clase "Object".

Al crear la clase "Object" como clase base, se establece una estructura común para todos los objetos y se definen las funcionalidades básicas que se esperan de ellos.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Java/Semana5)

## Hashcode y equals:

En la programación orientada a objetos, los métodos "hashCode()" y "equals()" son métodos definidos en la clase "Object" que se utilizan para comparar objetos y realizar operaciones relacionadas con la igualdad.

- hashCode(): El método "hashCode()" devuelve un valor entero que representa de manera única el objeto. Este valor se utiliza en diversas estructuras de datos, como las tablas hash, para mejorar el rendimiento en la búsqueda y comparación de objetos. Dos objetos iguales deben tener el mismo código hash, pero dos objetos con el mismo código hash no necesariamente son iguales.

- equals(): El método "equals()" se utiliza para comparar dos objetos y determinar si son iguales o no. Este método se puede sobrescribir en las clases derivadas para proporcionar una comparación personalizada según las necesidades del programador. Por defecto, el método "equals()" compara la igualdad de referencia, es decir, verifica si los dos objetos apuntan a la misma ubicación de memoria.

Al sobrescribir el método "equals()", se debe garantizar que la comparación sea coherente con el método "hashCode()", es decir, si dos objetos son iguales según el método "equals()", entonces sus códigos hash deben ser iguales.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Java/Semana5)

## Clases Abstractas (abstract):

Una clase abstracta es una clase que no se puede instanciar directamente, sino que sirve como plantilla o base para otras clases derivadas. Una clase abstracta se define utilizando la palabra clave "abstract" y puede contener métodos abstractos y métodos concretos.

Los métodos abstractos son métodos declarados sin una implementación en la clase abstracta. Estos métodos deben ser implementados en las clases derivadas. Una clase que contiene al menos un método abstracto se considera una clase abstracta, y cualquier clase que herede de ella debe proporcionar una implementación para todos los métodos abstractos.

Las clases abstractas se utilizan para definir una interfaz común y establecer un conjunto de métodos que deben ser implementados por las clases derivadas. Proporcionan una forma de lograr la abstracción y la generalización en la programación orientada a objetos.

Además de los métodos abstractos, una clase abstracta puede contener métodos concretos que proporcionan una implementación predeterminada. Estos métodos pueden ser heredados y utilizados directamente por las clases derivadas sin necesidad de implementarlos nuevamente.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Java/Semana5)

En resumen, las clases abstractas proporcionan una estructura común y definición de métodos para las clases derivadas, al tiempo que permiten una mayor flexibilidad y extensibilidad en el diseño de aplicaciones orientadas a objetos.





