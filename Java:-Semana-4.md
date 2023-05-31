# Java: Semana 4

## Sobreescritura de métodos (Overriding):

La sobreescritura de métodos, también conocida como overriding en inglés, es un concepto de la programación orientada a objetos que permite a una clase hija proporcionar una implementación diferente de un método que ya está definido en su clase padre. Esto significa que la clase hija define un método con la misma firma (nombre, parámetros y tipo de retorno) que el método de la clase padre. Al hacerlo, el método de la clase hija "sobrescribe" el comportamiento del método de la clase padre, permitiendo modificar su lógica para adaptarse a las necesidades específicas de la clase hija. La sobreescritura de métodos es una forma importante de lograr el polimorfismo en la programación orientada a objetos.

La estructura básica de la sobreescritura de métodos implica lo siguiente:

Una clase padre que define un método.
Una clase hija que hereda de la clase padre y desea modificar la implementación del método.
En la clase hija, se declara un método con la misma firma (nombre, parámetros y tipo de retorno) que el método de la clase padre.
El nuevo método de la clase hija proporciona una implementación diferente al método de la clase padre.
Cuando se llama al método en una instancia de la clase hija, se ejecuta la implementación del método de la clase hija en lugar de la implementación del método de la clase padre.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Java/Semana4)

## Polimorfismo:
El polimorfismo es un principio fundamental de la programación orientada a objetos que permite que un objeto pueda tomar diferentes formas o comportarse de diferentes maneras. En el contexto de la herencia, el polimorfismo se logra a través de la sobreescritura de métodos y la vinculación dinámica. Esto significa que un objeto de una clase específica puede ser tratado como un objeto de una clase más general, lo que permite que los métodos de la clase más general sean invocados en el objeto específico. El polimorfismo proporciona flexibilidad y extensibilidad en el diseño de programas, ya que los objetos pueden responder de manera diferente a la misma llamada de método según su tipo real.

El polimorfismo es un principio o concepto que se puede aplicar en diferentes formas en la programación orientada a objetos. Sin embargo, hay elementos comunes en su implementación:

La existencia de una jerarquía de clases donde una clase más general (clase padre) tiene uno o más métodos que pueden ser sobreescritos por las clases hijas.
Una clase hija que hereda de la clase padre y proporciona una implementación diferente para el método heredado.
La capacidad de tratar una instancia de una clase hija como si fuera una instancia de la clase padre, lo que permite invocar el método heredado en la instancia de la clase hija.
La selección del método específico a ejecutar se realiza en tiempo de ejecución, basándose en el tipo real del objeto.
### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana4/Polimorfismo.java)

## Instancia:

En programación orientada a objetos, una instancia se refiere a un objeto concreto creado a partir de una clase. Una clase es una plantilla o un plano para crear objetos, mientras que una instancia es el objeto real que se crea utilizando esa plantilla. Cada instancia tiene su propia copia de los atributos definidos en la clase, lo que significa que los cambios realizados en una instancia no afectarán a las demás instancias de la misma clase. Las instancias son independientes entre sí y pueden tener diferentes valores en sus atributos, lo que les permite representar entidades individuales con características únicas en un programa.

La estructura básica de una instancia en programación orientada a objetos implica lo siguiente:

Una clase que define los atributos y métodos que tendrán los objetos creados a partir de ella.
La creación de un objeto utilizando la clase como plantilla, lo que se conoce como instanciación.
Cada instancia tiene su propia copia de los atributos definidos en la clase, lo que permite que los objetos tengan valores únicos en sus atributos.
Las instancias pueden acceder y modificar sus atributos, así como invocar los métodos definidos en la clase.
Las instancias son independientes entre sí y pueden existir múltiples instancias de una misma clase.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Java/Semana4)






