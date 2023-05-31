# JavaScript semana 1:
## Ciclos:
En JavaScript los bucles (loops) son utilizados para realizar tareas repetitivas con base en una condición. Las condiciones típicamente devuelven true (verdadero) o false(falso) al ser evaluados. El bucle continuará ejecutándose hasta que la condición devuelva  false.

Los tres tipos más comunes de bucles son:

### for
Sintaxis:
for ([initializacion]); [condicion]; [expresion-final]) {
   // sentencias
}
1. Inicialización 
Sucede antes de la primera ejecución del bucle. Esta expresión es comúnmente utilizada para crear contadores. Las variables creadas tienen un alcance (scope) limitado al cuerpo del bucle. Una vez que el bucle ha terminado su ejecución las variables son destruidas.
2. condición 
Expresión que es evaluada antes de la ejecución de cada iteración. Si se omite, esta expresión es evaluada como verdadera. Si devuelve true, la sentencia del cuerpo del bucle se ejecuta. Si devuelve false, el bucle se detiene.
3. expresión-final
Expresión que se ejecuta luego de cada iteración. Usualmente es utilizada para incrementar un contador. Pero también puede ser utilizada para decrementar el contador.
4. sentencia o declaración
Código que será ejecutado repetidamente por el bucle.

Cualquiera de estas tres expresiones o la sentencia del cuerpo del bucle pueden ser omitidas. Los bucles For son comúnmente utilizados para contar un cierto número de iteraciones para repetir una sentencia. Puedes utilizar una sentencia break para salir del bucle antes que la expresión de condición devuelva false.
### while
Sintaxis:
while (condicion)

{

  sentencia(s);

}

El bucle while empieza por evaluar la condición. Si la condición es verdadera (devuelve true), entonces las sentencias son ejecutadas. Si la condición es falsa (devuelve false), entonces las sentencias no son ejecutadas. Luego el bucle finaliza.

1. sentencia(s): Una sentencia es código que se ejecuta si la condición devuelve verdadero ( true ).

2. condición: Es una expresión booleana (Boolean) que es evaluada antes de cada paso (iteración) por el bucle. Si esta condición evalúa a verdadero ( true ), las sentencias son ejecutadas. Cuando la condición evalúa a falso ( false ), la ejecución continúa con la siguiente sentencia luego del bucle while.

### do while
Sintaxis:
do {

   *Sentencias;*

} while (*condicion*);


El bucle  do...while está cercanamente relacionado al bucle while . En el bucle  do...while , la condición se evalúa al final y se ejecuta al menos una vez.
1. sentencia(s): Una sentencia es ejecutada por lo menos una vez antes de que la condición o expresión booleana sea evaluada y es re-ejecutada cada vez que la condición devuelve true.

2. condición: Aquí la condición es una expresión booleana. Si la expresión booleana evalúa a true, las sentencias son ejecutadas de nuevo. Cuando la expresión booleana devuelve false, el bucle finaliza.

### Break y Continue

Las sentencias break y continue permiten manipular el comportamiento normal de los bucles for para detener el bucle o para saltarse algunas repeticiones. Concretamente, la sentencia break permite terminar de forma abrupta un bucle y la sentencia continue permite saltarse algunas repeticiones del bucle.

### Etiqueta Labels

En JavaScript, las etiquetas "labels" se utilizan para identificar bloques de código y permitir saltos controlados a esos bloques desde otras partes del código. La sintaxis para una etiqueta es simplemente un identificador seguido de dos puntos.

Las etiquetas en JavaScript se utilizan en conjunto con las instrucciones "break" y "continue" para controlar el flujo de ejecución dentro de bucles y estructuras de control.

Ejemplo:
etiqueta1: for (var i = 0; i < 5; i++) {
  etiqueta2: for (var j = 0; j < 5; j++) {
    if (j === 3) {
      break etiqueta1; // Salta al final de la etiqueta1
    }
    console.log(i, j);
  }
}

### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Javascript/Primer%20semana)

