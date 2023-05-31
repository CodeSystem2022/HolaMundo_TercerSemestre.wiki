# JavaScript semana 3:
## Funciones:
En términos generales, una función es un "subprograma" que puede ser llamado por código externo (o interno en caso de recursión) a la función. Al igual que el programa en sí mismo, una función se compone de una secuencia de declaraciones, que conforman el llamado cuerpo de la función. Se pueden pasar valores a una función, y la función puede devolver un valor.

En JavaScript, las funciones son objetos de primera clase, es decir, son objetos y se pueden manipular y transmitir al igual que cualquier otro objeto. Concretamente son objetos.
Toda función en JavaScript es un objeto Function.

Las funciones no son lo mismo que los procedimientos. Una función siempre devuelve un valor, pero un procedimiento, puede o no puede devolver un valor.

Los parámetros en la llamada a una función son los argumentos de la función. Los argumentos se pasan a las funciones por valor. Si la función cambia el valor de un argumento, este cambio no se refleja globalmente ni en la llamada de la función. Sin embargo, las referencias a objetos también son valores, y son especiales: si la función cambia las propiedades del objeto referenciado, ese cambio es visible fuera de la función.

### Return:

Para devolver un valor especifico distinto del predeterminado, una función debe tener una sentencia return, que especifique el valor a devolver. Una función sin una instrucción return devolverá el valor predeterminado. En el caso de un constructor llamado con la palabra clave new, el valor predeterminado es el valor de su parametro. Para el resto de funciones, el valor predeterminado es undefined.

### Función Anónima
El nombre de la función se puede omitir, y ahi se conoce como anónima
Sintaxis:
let x = function(a, b){ return a + b}


### Self e Invoking(Autoejecutables)
Las funciones autoejecutables en JavaScript son uno de los patrones de diseño más particulares de este lenguaje de programación. Como su nombre indica, este patrón de diseño se caracteriza porque las funciones se llaman a sí mismas después de ser declaradas. Esto quiere decir que se ejecutarán de manera inmediata después de ser creadas.
Sintaxis:
(function ( ) {

}) ( );

Las funciones autoejecutables en JavaScript nos ahorran el hecho de declarar una función y llamarla en pasos separados, uniendo este proceso de manera inmediata. Esto nos permite declarar, ejecutar y desechar una función en tan solo una sección de código. Por ello, este patrón de diseño se utiliza en varios escenarios. A continuación, te mencionamos algunos.


### Funciones flecha

Una expresión de función flecha es una alternativa compacta a una expresión de función tradicional, pero es limitada y no se puede utilizar en todas las situaciones.
Diferencias y limitaciones:

* No tiene sus propios enlaces a this o super y no se debe usar como [métodos](https://developer.mozilla.org/es/docs/Glossary/Method).
* No tiene argumentos o palabras clave new.target.
* No apta para los métodos call, apply y bind, que generalmente se basan en establecer un [ámbito o alcance](https://developer.mozilla.org/es/docs/Glossary/Scope)
* No se puede utilizar como [constructor](https://developer.mozilla.org/es/docs/Glossary/Constructor).
* No se puede utilizar yield dentro de su cuerpo.

Sintaxis:
let sum = (a, b) => a + b;

### Hoisting

En JavaScript, hoisting te permite usar funciones y variables antes de que se hayan declarado

#### Hoisting con var
Cuando el intérprete hace hoisting de una variable declarada con var, inicializa su valor a undefined. La primera línea de código a continuación muestra undefined

#### Hoisting con let y const
Las variables declaradas con let y const también reciben hoisting, pero no son inicializadas con un valor por defecto. Acceder a una variable declarada con let o const antes de que sea declarada resulta en un ReferenceError:

### Paso por valor y paso por referencia

La diferencia entre pasar una variable por valor y por referencia en JavaScript es su relación con lo que sucede dentro y fuera de la función. Cuando pasamos una reference variable javascript, lo que «ocurre» dentro de la función «repercute» fuera de ella. 
Mientras tanto, cuando pasamos una variable por valor, lo que «ocurre» dentro de la función, «se queda» en la función, sin alterar el resto del código.


### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Javascript/Tercera%20semana)
