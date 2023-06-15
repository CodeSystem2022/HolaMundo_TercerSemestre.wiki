# Java: Semana 10

Este código es un programa que permite agregar personas a una lista y luego listarlas. A continuación, se proporciona una explicación basada en los conceptos clave:

## Clase Persona:

Esta clase representa a una persona y tiene los campos id, nombre, tel y email.
El campo numeroPersonas es un atributo estático que se utiliza para asignar un identificador único a cada instancia de Persona.
La clase tiene dos constructores: uno sin parámetros y otro con parámetros para establecer los valores de los campos nombre, tel y email.
También tiene métodos getters y setters para acceder y modificar los campos.
El método toString() se sobrescribe para proporcionar una representación en forma de cadena de la instancia de Persona, que incluye todos los campos.
De manera resumida, el programa permite agregar personas a una lista y listarlas utilizando una serie de opciones de menú. Las personas se representan mediante la clase Persona y se almacenan en una lista personas. El código demuestra el uso de estructuras de control, métodos, listas y manipulación de objetos en Java.

### [Ejemplo de Código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/semana10/Java/Semana10/Lecci%C3%B3n11/ListaPersonas/src/Persona.java)

## Clase ListadoPersonasApp:

Esta clase contiene el método main, que es el punto de entrada del programa.
El programa utiliza un bucle while para mostrar un menú y realizar operaciones hasta que el usuario decida salir.
Dentro del bucle, se invoca el método mostrarMenu() para mostrar las opciones del menú y luego se ejecuta el método ejecutarOperacion() para realizar la operación seleccionada por el usuario.

### [Ejemplo de Código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/semana10/Java/Semana10/Lecci%C3%B3n11/ListaPersonas/src/ListadoPersonasApp.java)


## Método mostrarMenu():

Este método muestra las opciones disponibles en el menú y solicita al usuario que ingrese una opción.
Método ejecutarOperacion(Scanner entrada, List<Persona> personas):

Este método toma la opción ingresada por el usuario y realiza la operación correspondiente.
Si la opción es 1, se solicita al usuario que ingrese el nombre, teléfono y correo de una persona. Luego se crea un objeto Persona y se agrega a la lista personas.

Si la opción es 2, se muestra el listado de personas almacenadas en la lista personas utilizando el método forEach.

Si la opción es 3, se muestra un mensaje de despedida y se establece la variable salir en true, lo que hace que el bucle while termine y el programa finalice.

Si la opción no coincide con ninguna de las anteriores, se muestra un mensaje de opción incorrecta.


### [Ejemplo de Código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/semana10/Java/Semana10/Lecci%C3%B3n11/ListaPersonas/src/ListadoPersonasApp.java)
 




