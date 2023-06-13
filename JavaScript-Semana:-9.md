# JavaScript Semana: 9

La herencia es un concepto fundamental en la programación orientada a objetos que permite crear nuevas clases basadas en clases existentes, aprovechando y extendiendo su funcionalidad. En JavaScript, la herencia se logra mediante el uso de prototipos.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/fdba20c5-71b8-4764-8797-873c9da4b97e)

A continuación, se explica el código proporcionado paso a paso:

## Creación de la Clase Persona:

En este punto, se define la clase Persona, que servirá como clase base para las clases Empleado y Cliente.
La clase Persona contiene propiedades y métodos comunes que se aplican a cualquier persona, como nombre y apellido.
El constructor Persona se utiliza para inicializar los valores de las propiedades.

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Javascript/Novena%20semana/Persona.js)

## Creación de la Clase Empleado:

La clase Empleado se crea utilizando la palabra clave class y la sintaxis extends Persona, lo que indica que Empleado hereda de Persona.
Al heredar de Persona, la clase Empleado tiene acceso a las propiedades y métodos definidos en la clase Persona.
En este caso, se añade una propiedad adicional puesto específica de los empleados, y se utiliza el constructor super() para llamar al constructor de la clase Persona y establecer las propiedades heredadas.

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Javascript/Novena%20semana/Empleado.js)

## Creación de la Clase Cliente:

La clase Cliente también se crea utilizando class y extends Persona, heredando de la clase Persona.
Se agrega una propiedad adicional codigo específica de los clientes y se llama al constructor de Persona utilizando super() para inicializar las propiedades heredadas.


### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Javascript/Novena%20semana/Cliente.js)

## Cargando todo en una sola plantilla:

Esta parte del código muestra cómo se pueden definir las clases Persona, Empleado y Cliente en un solo archivo, con cada definición de clase separada.
Prueba Clase Persona:

En este punto, se realizan pruebas creando una instancia de la clase Persona llamada persona1 y se imprimen los valores de sus propiedades utilizando console.log().
Esto muestra cómo se puede utilizar la clase Persona para crear objetos y acceder a sus propiedades.

## Prueba Clase Empleado:

Se realiza una prueba similar a la anterior, pero creando una instancia de la clase Empleado llamada empleado1.
Se imprimen los valores de las propiedades heredadas de la clase Persona y la propiedad adicional puesto definida en la clase Empleado.
Prueba Clase Cliente:

Al igual que las pruebas anteriores, se crea una instancia de la clase Cliente llamada cliente1 y se imprimen los valores de las propiedades heredadas de Persona y la propiedad adicional codigo de Cliente.

A modo de cierre, la herencia en JavaScript permite crear jerarquías de clases, donde las clases hijas pueden heredar y extender las propiedades y métodos de las clases padres. Esto permite una estructura de código más modular y reutilizable al aprovechar la funcionalidad existente y agregar características adicionales específicas a cada clase.

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Javascript/Novena%20semana/PruebaPersonas.js)




