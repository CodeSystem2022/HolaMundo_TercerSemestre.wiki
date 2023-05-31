# JavaScript semana 6 y 7:
## Clases:
Una clase sólo es una forma de organizar código de forma entendible con el objetivo de simplificar el funcionamiento de nuestro programa. Además, hay que tener en cuenta que las clases son «conceptos abstractos» de los que se pueden crear objetos de programación, cada uno con sus características concretas..
En primer lugar tenemos la clase. La clase es el concepto abstracto de un objeto, mientras que el objeto es el elemento final que se basa en la clase

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/111799490/09498113-cc1b-4578-903c-f4daf4cff8c7)

### Crear Clase
Se le llama instanciar una clase, crear un objeto o crear una instancia a la acción de crear un nuevo objeto basado en una clase particular. Esta acción la realizamos a través de la palabra clave new, seguida del nombre de la clase, la cuál puede tener parámetros, en cuyo caso se controlarían desde un constructor, concepto que veremos más adelante.

En Javascript, para instancia una clase, se utiliza una sintaxis muy similar a otros lenguajes como, por ejemplo, Java. Es tan sencillo como escribir lo siguiente:

* Declaración de una clase (de momento, vacía)
`class Animal {}`

* Crear (instanciar) un objeto basada en una clase
`const pato = new Animal();`

### Herencia de Clases
A grandes rasgos, se puede denominar herencia de clases a la característica donde una clase hija obtiene las propiedades y métodos de una clase padre porque se ha establecido una relación entre ambas. Esa relación se establece a través de la palabra clave extends

Sintaxis:
`// Clase padre`
`class Forma {`
  `constructor() {`
    `console.log("Soy una forma geométrica.");`
  `}`
`}`

`// Clase hija`
`class Cuadrado extends Forma {`
  `constructor() {`
    `super();`
    `console.log("Soy un cuadrado.");`
  `}`
`}`

### Método Super()
El método especial super() se encarga de llamar al constructor de la clase padre (también denominada superclase, de ahí su nombre), por lo que funcionará en cascada e irá ejecutando primero el constructor del padre, y luego el texto del constructor del hijo. Recuerda que es obligatorio llamar a super() en el constructor de la clase hija antes de acceder a una propiedad mediante this.

### Sobreescritura
Modifica el comportamiento definido de algún método de la clase padre

### ToString
El método toString() retorna una cadena representando el código fuente de la función. Con esto accedemos a atributos y métodos de manera dinámica.

Sintaxis:
`function.toString(indentation)`


### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Javascript/Sexta%20semana/05-03-clases.js)
### [Código de ejemplo2](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Javascript/Septima%20Semana/05-03-clases.js)

### [POLIMORFISMO Y SUS TIPOS](https://www.instintoprogramador.com.mx/2020/11/polimorfismo-en-javascript.html)