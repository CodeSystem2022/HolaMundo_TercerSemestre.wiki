# JavaScript semana 4 y 5:
## Objetos:
En Javascript, existe un tipo de dato llamado objeto . Una primera forma de verlo, es como una variable especial que puede contener más variables en su interior. De esta forma, tenemos la posibilidad de organizar múltiples variables de la misma temática en el interior de un objeto.Las formas de describir diferentes formas de construir objetos en JavaScript. Estas son:

* Objeto literal
* Object.create()
* Clases
* Funciones de Fábrica

### Crear objeto

`const objeto = new Object();    // Evitar esta sintaxis en Javascript (no se suele usar)`          
`const objeto = {};             //Esta es la forma correcta`

### Función Anónima
El nombre de la función se puede omitir, y ahi se conoce como anónima
Sintaxis:
`let x = function(a, b){ return a + b}`


### Propiedades dentro de un objeto
`const player = {`
  `name: "Manz",`
  `life: 99,`
  `power: 10,`
`};`

Cada variable dentro del objeto es una propiedad

#### Acceder a las propiedades
* Notación con puntos (preferida)
`console.log(player.name);     // Muestra "Manz"`
`console.log(player.life);     // Muestra 99`

* Notación con corchetes
`console.log(player["name"]);  // Muestra "Manz"`
`console.log(player["life"]);  // Muestra 99`


### Añadir propiedades al objeto
También podemos añadir propiedades al objeto después de haberlo creado, y no sólo en el momento de crear el objeto. Veamos un ejemplo equivalente al anterior donde crearemos las propiedades, pero tras haber creado el objeto:

* FORMA 1: A través de notación con puntos
`const player = {};`

`player.name = "Manz";`
`player.life = 99;`
`player.power = 10;`

* FORMA 2: A través de notación con corchetes
`const player = {};`

`player["name"] = "Manz";`
`player["life"] = 99;`
`player["power"] = 10;`


### Eliminar propiedades
El operador delete de JavaScript remueve una propiedad de un objeto; si no se mantienen más referencias a la misma propiedad, eventualmente se libera automáticamente.

Sintaxis:

`delete expresion`

### Método get y set
los getters y los setters son construcciones habituales de los objetos que permiten acceder a valores o propiedades, sin revelar la forma de implementación de las clases. En pocas palabras, permiten encapsular los objetos y evitar mantenimiento de las aplicaciones cuando la forma de implementar esos objetos cambia.

Utilidad aparte, en la práctica son simplemente métodos que te permite acceder a datos de los objetos, para leerlos o asignar nuevos valores. El setter lo que hace es asignar un valor y el getter se encarga de recibir un valor.

Los get y los set de Javascript se denominan técnicamente accessors o también "Object Accessors". Seguramente encontrarás esta terminología en documentación diversa de Javascript, por lo que deberías conocer el término.

Otra manera de denominar este tipo de miembros de objetos es con el nombre de propiedades computadas o "computed properties" en inglés.

Sintaxis:

`let obj = {`
  `get propName() {`
    `// getter, el código ejecutado para obtener obj.propName`
  `},`

  `set propName(value) {`
    `// setter, el código ejecutado para asignar obj.propName = value`
  `}`
`};`

### Prototype 
Los prototipos son un mecanismo mediante el cual los objetos en JavaScript heredan características entre sí.

Sintaxis:
`function Punto2D(x, y) {`
  `this.x = x;`
  `this.y = y;`
`}`

Al declararse la función Punto2D, una propiedad predeterminada llamada  prototype será creada para ella (ten en cuenta que, en JavaScript, una función es también un objeto). La propiedad prototype es un objeto que contiene una propiedad constructor y su valor es la función Punto2D: Punto2D.prototype.constructor = Punto2D. Y cuando tú llamas a Punto2D con la palabra reservada new, los objetos recién creados heredarán todas las propiedades de Punto2D.prototype.

### Call y Apply

La única diferencia reside en el segundo argumento, donde call() será un listado de argumentos infinito y apply() será un array.

Call es una función que te ayuda a cambiar el contexto de la función de invocación. En términos sencillos, te ayuda a reemplazar el valor de thisdentro de una función con el valor que quieras.

Apply es muy similar a call. La única diferencia es que apply puede pasar una matriz como una lista de argumentos.

Sintaxis Call:
`func.call(thisObj, args1, args2, ...)`

* func es una función que necesita ser invocada con un thisobjeto diferente
* thisObj es un objeto o un valor que debe reemplazarse con la thispalabra clave presente dentro de la funciónfunc
* args1, args2 son argumentos que se pasan a la función de invocación con el thisobjeto modificado.

Sintaxis Apply:
`func.apply(thisObj, argumentsArray);`

* func es una función que necesita ser invocada con un thisobjeto diferente
* thisObj es un objeto o un valor que debe reemplazarse con la thispalabra clave presente dentro de la funciónfunc
* argumentsArray puede ser una matriz de argumentos, un objeto de matriz o la palabra clave arguments en sí.


### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Javascript/Cuarta%20semana)
### [Código de ejemplo2](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Javascript/Quinta%20semana)
