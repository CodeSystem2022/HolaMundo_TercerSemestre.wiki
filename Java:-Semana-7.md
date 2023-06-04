# Java: Semana 7

## Manejo de Interfaces

En Java, una interfaz es una colección de métodos abstractos que definen un conjunto de comportamientos que una clase puede implementar. Proporciona un mecanismo para la abstracción y la implementación de la herencia múltiple, lo que permite que una clase implemente múltiples interfaces.

Una interfaz en Java se define utilizando la palabra clave "interface" y puede contener métodos abstractos, constantes y métodos default desde Java 8 en adelante. Los métodos abstractos en una interfaz no tienen implementación y solo declaran la firma del método, es decir, el nombre del método, los parámetros y el tipo de retorno. Las constantes en una interfaz son por defecto de tipo static y final, lo que significa que no pueden ser modificadas y están disponibles para todas las clases que implementan la interfaz.

Una clase en Java puede implementar una o varias interfaces utilizando la palabra clave "implements". Al implementar una interfaz, la clase debe proporcionar una implementación para todos los métodos abstractos definidos en la interfaz. Una clase también puede implementar múltiples interfaces, lo que permite la herencia múltiple de comportamientos.

Las interfaces en Java se utilizan para establecer un contrato entre las clases que las implementan. Esto significa que cualquier clase que implemente una interfaz debe proporcionar una implementación para todos los métodos declarados en la interfaz. Esto promueve la coherencia y la consistencia en el diseño de software, ya que garantiza que las clases que implementan la misma interfaz tengan un conjunto común de comportamientos.

Además de los métodos abstractos, las interfaces en Java pueden contener métodos default desde Java 8 en adelante. Estos métodos proporcionan una implementación predeterminada para un método en una interfaz. Las clases que implementan la interfaz pueden optar por utilizar la implementación predeterminada o proporcionar su propia implementación. Esto permite agregar métodos a las interfaces sin romper la compatibilidad con las clases existentes que las implementan.

En resumen, las interfaces en Java son una forma de definir un contrato de comportamiento que las clases pueden implementar. Proporcionan abstracción, permiten la herencia múltiple de comportamientos y promueven la coherencia y la consistencia en el diseño del software.

## Estructura básica de una interfaz en Java:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/7a63cd3c-e337-41eb-9b7b-81acc1aa221f)

## Explicación de los elementos de la estructura:

La palabra clave interface se utiliza para declarar una interfaz en Java.
El nombre de la interfaz sigue las convenciones de nomenclatura de Java y debe ser un identificador válido.
Los métodos abstractos no tienen una implementación y solo declaran la firma del método, incluyendo el tipo de retorno, el nombre del método y los parámetros. Los métodos abstractos no tienen cuerpo y se terminan con un punto y coma (;).
Las constantes en una interfaz se declaran como variables estáticas y finales, lo que significa que no pueden ser modificadas y están disponibles para todas las clases que implementan la interfaz.
Los métodos default (disponibles desde Java 8 en adelante) proporcionan una implementación predeterminada para un método en una interfaz. Estos métodos se declaran utilizando la palabra clave default y pueden tener una implementación en el cuerpo del método.
Los modificadores de acceso (public, private, etc.) no son necesarios para los métodos abstractos y las constantes de una interfaz, ya que son implícitamente públicos y estáticos.
Es importante tener en cuenta que una clase en Java puede implementar múltiples interfaces utilizando la palabra clave implements, separando las interfaces con comas.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/9302c904-3f99-406c-ae4a-f68c70d6ede3)

Al implementar una interfaz, la clase debe proporcionar una implementación para todos los métodos abstractos definidos en las interfaces que implementa.

Las interfaces en Java también pueden heredar de otras interfaces utilizando la palabra clave extends, lo que permite la herencia de interfaces.


### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Java/Semana7/Interfaces)














