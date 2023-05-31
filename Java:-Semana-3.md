# Java: Semana 3

A continuación, se verán los ejemplos de la clases 3 de java y otras fuentes para ir entendiendo los diversos conceptos:

 ### Manejo del forEach:

El método forEach es utilizado en muchos lenguajes de programación para iterar sobre una colección de elementos y aplicar una acción a cada uno de ellos. En el contexto de Java, forEach se utiliza principalmente con las colecciones implementadas en la interfaz Iterable, como las listas, conjuntos y mapas. Se puede usar forEach para recorrer una colección y aplicar una función o una expresión lambda a cada elemento sin la necesidad de utilizar un bucle explícito.

Por ejemplo, considera una lista de números:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/fd6848c0-bb55-4706-aed5-f42ce84016c6)

numeros.forEach(numero -> System.out.println(numero));
En este caso, la expresión lambda numero -> System.out.println(numero) se aplicará a cada número en la lista, imprimiéndolos en la consola.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana3/ForEach-Persona.java)

### Autoboxing y Unboxing:
Autoboxing y unboxing son conceptos relacionados con la conversión automática entre tipos primitivos y sus respectivos tipos de envoltura (wrapper) en Java.

En Java, el autoboxing es un mecanismo que permite convertir automáticamente un tipo primitivo en su correspondiente clase envolvente (wrapper class) y viceversa, sin que el programador tenga que hacerlo explícitamente. Por ejemplo, cuando se asigna un valor de tipo int a una variable de tipo Integer, o cuando se agrega un valor de tipo int a una colección de objetos Integer, el autoboxing convierte automáticamente el valor int en un objeto Integer. De manera similar, cuando se extrae un valor de una colección de objetos Integer y se asigna a una variable de tipo int, el autoboxing convierte automáticamente el objeto Integer en un valor int.

El autoboxing se introdujo en Java 5 para simplificar el código y hacerlo más legible. Antes de la introducción del autoboxing, era necesario realizar conversiones explícitas de tipos primitivos a objetos y viceversa utilizando métodos como Integer.valueOf() o intValue(), lo que hacía el código más tedioso de escribir y de leer. Por ejemplo, el siguiente código muestra cómo se puede utilizar el autoboxing para asignar un valor int a una
    variable Integer:
    int valorEntero = 42;
    Integer valorInteger = valorEntero; // Autoboxing de int a Integer

En este ejemplo, el valor int 42 se convierte automáticamente en un objeto Integer a través del autoboxing al asignarlo a la variable: ---> valorInteger.
Es importante tener en cuenta que el autoboxing puede tener un impacto en el rendimiento de una aplicación, ya que implica una sobrecarga adicional para la JVM en la creación de objetos y la gestión de memoria. Por lo tanto, se recomienda utilizar el autoboxing con moderación y siempre tener en cuenta su impacto en el rendimiento de la aplicación.

El autoboxing se refiere a la conversión automática de un tipo primitivo a su tipo de envoltura correspondiente. Por ejemplo, cuando se asigna un valor entero a un objeto Integer, el valor se envuelve automáticamente en un objeto Integer.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/42365395-e390-4904-93a4-2e0ce4746bc5)

El unboxing, por otro lado, es la conversión automática de un tipo de envoltura a su tipo primitivo correspondiente. Por ejemplo, cuando se asigna un objeto Integer a una variable int, el valor se extrae automáticamente del objeto Integer.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/926f2570-379b-45f1-8764-fb49ce40d637)

Estos mecanismos de autoboxing y unboxing son útiles cuando trabajas con colecciones genéricas, que solo aceptan objetos y no tipos primitivos.
### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana3/Manejo%20de%20archivos.java)

### Modificadores de acceso public:

<p>
<img src="https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/52298cda-3d95-4ccd-9daf-d127116a4065" width=500px"  >
</p>
<p>
<img src="https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/a8cbeb35-2458-4438-b1bc-9e0cd6ffbc2a)" width=500px"  >
</p>

En Java, el modificador de acceso public es uno de los cuatro modificadores de acceso que se utilizan para controlar la visibilidad de las clases, métodos y variables en el programa.

Cuando se declara una clase, método o variable con el modificador public, se hace accesible desde cualquier parte del programa, ya sea desde la misma clase, desde otras clases dentro del mismo paquete o desde clases externas.

Por ejemplo, si se tiene una clase llamada MiClase declarada como public, se puede acceder a ella desde cualquier otra clase:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/66719bbd-8ceb-4573-b02e-b9dd643911a5)
### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana3/Mod-Acc-public-TestModificadoresAcceso.java)

### Modificadores de acceso protected:

<p>
<img src="https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/81f1d565-7e5a-4b6b-92bd-5a94589bb0ac" width=500px"  >
</p>

El modificador de acceso protected también se utiliza para controlar la visibilidad de clases, métodos y variables en Java. Sin embargo, tiene un alcance más restringido que el modificador public.

Cuando se declara una clase, método o variable con el modificador protected, se hace accesible desde la misma clase, desde otras clases dentro del mismo paquete y desde clases derivadas (subclases) incluso si se encuentran en paquetes diferentes.

Por ejemplo, si se tiene una clase llamada MiClase declarada como protected, se puede acceder a ella desde clases derivadas:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/f33e8a43-963d-4e3a-8243-98c510727656)
### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Java/Semana3/ModificadoresAcceso/src/Paquete1/Clase1.java)

### Modificadores de acceso default o package:
<p>
<img src="https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/8c967fb8-d2dd-4be3-9d76-e8a5b46602f3)" width=500px"  >
</p>

En Java, el modificador de acceso por defecto (también conocido como "package-private") se aplica cuando no se especifica ningún modificador de acceso. Este modificador permite el acceso a clases, métodos y variables dentro del mismo paquete, pero restringe el acceso desde paquetes externos.

Por ejemplo, si se tiene una clase sin ningún modificador de acceso:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/c337af52-1231-460d-a3d4-74c023f69443)

En este caso, la clase MiClase será accesible solo desde otras clases dentro del mismo paquete, pero no desde paquetes externos.
### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Java/Semana3)

### Modificador de acceso private:

<p>
<img src="https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/0edb10a2-29ba-4a36-9e01-9783c2f836be" width=500px"  >
</p>

El modificador de acceso private es el más restrictivo de todos los modificadores en Java. Cuando se declara una clase, método o variable como private, se restringe su acceso únicamente a la misma clase en la que se declara.

Por ejemplo, si tienes un método declarado como private:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/5a69acbe-ca48-4534-9fbb-26a1c6fee658)

En este caso, el método miMetodo solo puede ser accedido desde otros métodos dentro de la misma clase.

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Java/Semana3)





