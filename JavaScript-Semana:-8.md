# JavaScript Semana: 8

La palabra "static" en la programación se utiliza para indicar que un elemento (método o atributo) pertenece a la clase en sí misma en lugar de pertenecer a una instancia específica de la clase. Veamos cómo se utiliza en diferentes contextos:

## Métodos estáticos:

Los métodos estáticos se definen utilizando la palabra clave "static" y pueden ser llamados directamente en la clase sin necesidad de crear una instancia de la clase. Estos métodos no tienen acceso a los atributos no estáticos de la clase y se utilizan principalmente para realizar tareas que no dependen de un estado específico de un objeto.

## Atributos estáticos:

Los atributos estáticos también se definen utilizando la palabra clave "static". A diferencia de los atributos no estáticos, los atributos estáticos se comparten entre todas las instancias de una clase. Esto significa que todas las instancias de la clase comparten el mismo valor de un atributo estático.

## Atributos estáticos vs. No estáticos:

Los atributos no estáticos son específicos de cada instancia de la clase, lo que significa que cada instancia tiene su propia copia del atributo. Por otro lado, los atributos estáticos se comparten entre todas las instancias y solo existe una copia del atributo en la memoria.

## Uso de la palabra "static":

La palabra "static" se utiliza para indicar que un método o atributo pertenece a la clase en sí misma y no a las instancias individuales de la clase. Permite acceder a los elementos de la clase sin crear una instancia de la misma.

## Creación de constantes estáticas:

Una constante estática se define utilizando la palabra clave "static" y se utiliza para representar un valor que no cambiará durante la ejecución del programa. Se puede acceder a la constante a través de la clase sin necesidad de crear una instancia de la misma.

En resumen, la palabra "static" se utiliza en la programación para indicar que un método o atributo pertenece a la clase en sí misma en lugar de a una instancia específica de la clase. Esto permite el acceso directo a los elementos de la clase sin la necesidad de crear objetos y permite compartir valores entre todas las instancias de la clase. También se utiliza para crear constantes que no cambian durante la ejecución del programa.

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Javascript/Semana%208/clase_persona.js)

## Explicación del código: 

Este programa es un ejemplo de programación orientada a objetos en JavaScript. Define dos clases: Persona y Empleado.

La clase Persona tiene los siguientes atributos y métodos:

### Atributos:

contadorPersonas: Un atributo estático que se utiliza para llevar la cuenta de las instancias de la clase Persona.
email: Un atributo no estático con un valor predeterminado.

### Métodos:

- MAX_OBJ: Un método estático que simula una constante y devuelve el valor 5.
constructor(): El constructor de la clase Persona que inicializa los atributos _nombre, _apellido e idPersona si no se ha alcanzado el límite de instancias definido por MAX_OBJ.
- nombre y apellido: Métodos de acceso (getters y setters) para los atributos _nombre y _apellido.
nombreCompleto(): Un método que devuelve una cadena con el id, nombre y apellido de la persona.
- toString(): Un método que devuelve una cadena, en este caso, llamando al método nombreCompleto().
- saludar(): Un método estático que imprime el nombre y apellido de la persona pasada como argumento.
- saludar2(): Otro método estático que imprime un saludo genérico.

La clase Empleado es una subclase de Persona y agrega el atributo _departamento y redefine el método nombreCompleto() para incluir el departamento.

En el código se crean instancias de Persona y Empleado y se llaman a diferentes métodos para probar su funcionamiento. También se accede a los atributos estáticos y no estáticos de las clases.

En resumen, el programa muestra cómo se pueden crear clases, instancias, atributos y métodos en JavaScript, así como el concepto de herencia y polimorfismo.







