# Java semana 1:

## Herencia 

La herencia en Java es un mecanismo que permite crear una clase nueva a partir de una clase existente, aprovechando y extendiendo su funcionalidad. La clase existente se conoce como superclase o clase padre, y la nueva clase se conoce como subclase o clase hija. La subclase hereda todos los campos y métodos de la superclase, y puede agregar nuevos campos y métodos, así como modificar o sobrescribir los existentes.

La estructura básica de la herencia en Java es la siguiente:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/63aa28b6-1314-4f96-9b59-4168a91ce0c3)

En el código visto en la clase 1 de Java, se utiliza la herencia para crear diversas clases relacionadas entre sí. Hay que tener en cuenta que clase en Java es un concepto fundamental de la programación orientada a objetos (POO). Una clase se define como un modelo o plantilla que describe las propiedades y comportamientos que tendrán los objetos de ese tipo. En otras palabras, una clase es un plano o una especificación para crear objetos.

Una clase en Java puede contener campos (variables) para representar el estado del objeto, métodos que definen el comportamiento del objeto y constructores para inicializarlo. Los campos representan las características o datos que tiene un objeto, los métodos encapsulan las operaciones o acciones que puede realizar el objeto y los constructores se utilizan para crear nuevas instancias de la clase.

La definición de una clase en Java sigue una sintaxis específica. Por lo general, comienza con la palabra clave class, seguida del nombre de la clase en mayúscula (convención de nomenclatura de camel case). Dentro de las llaves {}, se declaran los campos, métodos y constructores de la clase.

Aquí se realiza una descripción de cada clase y su relación ejemplificada en un código visto en la clase 1 de Java. Se crea la clase hija ratón, desde la clase padre Dispositivo Entrada. Se crea un ID de cada objeto. Se efectúa un constructor desde clase padre con la finalidad de realizar un contador. Se explica a continuación:

### DispositivoEntrada:

 Es una clase base abstracta que representa un dispositivo de entrada genérico. Tiene dos campos, tipoEntrada y marca, y proporciona los métodos de acceso correspondientes (getTipoEntrada y getMarca). El método getter "getMarca()" devuelve el valor actual de la variable "marca", mientras que el método setter "setMarca()" cambia el valor de la variable "marca" por el valor especificado en el argumento.El método "toString()" devuelve una cadena que representa el objeto "DispositivoEntrada" que contiene la información sobre el tipo de entrada y la marca del dispositivo

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana1/DispositivoEntrada.java)

### Teclado y Raton: 
Son subclases de DispositivoEntrada que representan un teclado y un ratón, respectivamente. Cada una tiene campos adicionales específicos (idTeclado e idRaton) y un contador estático para asignar valores únicos a esos campos.

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana1/Teclado.java)
### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana1/Raton.java)

### Monitor: 
Es una clase independiente que representa un monitor. Tiene campos como idMonitor, marca y tamaño, y también tiene un contador estático para asignar valores únicos a idMonitor. No hereda de ninguna clase.

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana1/Monitor.java)

### Computadora: 
Es una clase que representa una computadora. Tiene campos como idComputadora, nombre, monitor, teclado y raton. No hereda directamente de ninguna clase, pero utiliza la composición al tener objetos de las clases Monitor, Teclado y Raton como campos.

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana1/Computadora.java)

### Orden: 

Es una clase que representa una orden de compra de computadoras. Tiene campos como idOrden y un arreglo de objetos Computadora. También tiene un contador estático para asignar valores únicos a idOrden y un límite máximo de computadoras que se pueden agregar. Proporciona métodos para agregar computadoras al arreglo y mostrar la orden.
### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana1/Orden.java)

### Método main de la clase mundoPC1

Se crean varios objetos de las diferentes clases mencionadas, se agregan a las órdenes y se muestra el contenido de las órdenes.

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana1/mundoPC.java)

## Constructores:
Un constructor es un método especial que se utiliza para inicializar objetos de una clase. Se llama automáticamente cuando se crea una instancia (objeto) de esa clase utilizando el operador new. El constructor se utiliza para establecer los valores iniciales de los campos (variables) de un objeto y realizar cualquier otra inicialización necesaria.

En Java, un constructor tiene el mismo nombre que la clase en la que se encuentra y no tiene un tipo de retorno declarado, ni siquiera void. Puede aceptar parámetros para inicializar los campos del objeto. Un constructor puede ser sobrecargado, lo que significa que puedes tener varios constructores con diferentes listas de parámetros.

### Constructor de Teclado:

1.Teclado(String tipoEntrada, String marca): 

Constructor que recibe el tipo de entrada y la marca del teclado. Llama al constructor de la clase base DispositivoEntrada utilizando super(tipoEntrada, marca) y también asigna un valor único al campo idTeclado.

2. Constructor de Raton:

Raton(String tipoEntrada, String marca): Constructor que recibe el tipo de entrada y la marca del ratón. Llama al constructor de la clase base DispositivoEntrada utilizando super(tipoEntrada, marca) y también asigna un valor único al campo idRaton.

3. Constructor de Monitor: 

Monitor(String marca, double tamanio): Constructor que recibe la marca y el tamaño del monitor. Asigna valores a los campos marca y tamaño, y también asigna un valor único al campo idMonitor.

4. Constructor de Computadora: 

Computadora(String nombre, Monitor monitor, Teclado teclado, Raton raton): 
Constructor que recibe el nombre, el monitor, el teclado y el ratón de la computadora. Asigna valores a los campos correspondientes, incluyendo un valor único al campo idComputadora.

5. Constructor de Orden: 
Orden(): Constructor vacío que inicializa el campo idOrden y crea un arreglo de Computadora con un tamaño máximo predefinido (MAX_COMPUTADORAS).

## Métodos:

Un método es un bloque de código que realiza una tarea específica. En Java, los métodos son acciones o comportamientos asociados a un objeto o a una clase. Pueden ser invocados para realizar una operación en los datos de un objeto o para realizar cálculos.

Un método se define en una clase y tiene una firma que incluye su nombre, lista de parámetros (opcional) y un tipo de retorno (siempre tiene un tipo de retorno, incluso si es void, que indica que el método no devuelve ningún valor).

Los métodos se utilizan para encapsular la lógica de un programa, dividirlo en tareas más pequeñas y reutilizables, y promover la modularidad y el mantenimiento del código. Pueden tener acceso a los campos y otros métodos de la clase en la que se definen.

Es importante tener en cuenta que los métodos pueden ser llamados desde otros métodos dentro de la misma clase, así como desde otras clases, siempre que se tenga una referencia válida al objeto de la clase.

En resumen, los constructores son métodos especiales utilizados para inicializar objetos de una clase, mientras que los métodos son bloques de código que realizan tareas específicas en una clase. Ambos son componentes fundamentales de la programación orientada a objetos y permiten la creación de objetos y la ejecución de acciones en ellos.

## Métodos utilizados en el código:

1. Método toString() en Teclado:

 toString(): Sobrescribe el método toString() de la clase base Object para mostrar información sobre el teclado, incluyendo el identificador único (idTeclado) y la información heredada de la clase base (DispositivoEntrada).

2. Método toString() en Raton:

toString(): Sobrescribe el método toString() de la clase base Object para mostrar información sobre el ratón, incluyendo el identificador único (idRaton) y la información heredada de la clase base (DispositivoEntrada).

3. Método mostrarOrden() en Orden:

mostrarOrden(): Muestra la información de la orden, incluyendo el identificador único (idOrden) y la lista de computadoras asociadas a esa orden.

4. Métodos de acceso en Monitor:

 - getMarca(): Devuelve la marca del monitor.
 - setMarca(String marca): Establece la marca del monitor.
 - getTamanio(): Devuelve el tamaño del monitor.
 - setTamanio(double tamanio): Establece el tamaño del monitor.
 - getIdMonitor(): Devuelve el identificador único del monitor.

5. Métodos de acceso en DispositivoEntrada:

- getTipoEntrada(): Devuelve el tipo de entrada del dispositivo.
- setTipoEntrada(String tipoEntrada): Establece el tipo de entrada del dispositivo.
- getMarca(): Devuelve la marca del dispositivo.
- setMarca(String marca): Establece la marca del dispositivo.

6. Métodos de acceso en Computadora:

Varios métodos de acceso (getIdComputadora(), getNombre(), getMonitor(), getTeclado(), getRaton()) para acceder a los campos correspondientes.

En resumen, el código muestra un ejemplo de uso de herencia y composición en Java para representar una estructura de objetos relacionados entre sí, como computadoras, monitores, teclados y ratones.



