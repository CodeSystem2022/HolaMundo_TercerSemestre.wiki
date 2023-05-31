# JavaScript semana 2:
## Arreglos:
En programación, un arreglo es una colección de elementos o cosas. Los arreglos guardan data como elementos y los regresan cuando los necesitas.
En JavaScript, los arreglos pueden ser una colección de elementos de cualquier tipo. Esto significa que tú puedes crear un arreglo  con elementos de tipo Cadena , Boolean, Número, Objetos, e incluso otros Arreglos.
La posición de un elemento en el arreglo es conocido como indice. En JavaScript, el indice del arreglo empieza con 0, e incrementa uno a uno con cada elemento.

Entonces, por ejemplo, en el arreglo de arriba, el elemento 100 es en indice 0, cierto si está en indice 1, 'freeCodeCamp' está en indice 2, y así.

El número de elementos en el arreglo determina su longitud. Por ejemplo, la longitud del arreglo de arriba es cuatro.

Curiosamente, los arreglos de JavaScript no tienen longitud fija. Tú puedes cambiar la longitud en cualquier momento asignando un valor numérico positivo. Aprenderemos más acerca de esto dentro de poco.

Los tres tipos más comunes de bucles son:

### Recorrer un arreglo:
Tu puedes acceder y traer elementos de un arreglo usando su indice. Tú necesitas usar la sintaxis square bracket para acceder a los elementos del arreglo.
const element = array[index];

También puedes iterar a través del arreglo usando el común bucle for o forEach, o cualquier otro bucle.

### Modificar el arreglo
#### Añadir elemento
Usa el método push() para añadir un elemento en el arreglo. El método push() añade un elemento  al final del arreglo.
El método push() añade un elemento al final del arreglo. Si tu quieres añadir un elemento al inicio del arreglo, vas a necesitar  usar el método unshift().

#### Eliminar elemento
La manera más sencilla de eliminar un solo elemento de un arreglo usando el método pop() . Cada vez que llamas el método pop(), este elimina un elemento del final de un arreglo. Entonces este regresa con el elemento eliminado  y cambia el arreglo original.
Usa el método shift() para eliminar un elemento desde el principio del arreglo. Como el método pop(),  shift()  regresa el elemento eliminado y cambia el arreglo original.

### Determinar si el valor es un arreglo

Tú puedes determinar si un valor es un arreglo usando el método Array.isArray(value). El método regresa verdadero si el valor que pasa es un arreglo.



### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Javascript/Segunda%20semana)
