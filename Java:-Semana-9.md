# Java: Semana 9
 
 El código versa sobre una calculadora simple en Java que realiza operaciones aritméticas básicas. A continuación, se explica cada parte del código:

### Importaciones:

Este código importa la clase Scanner del paquete java.util, que se utiliza para leer la entrada del usuario.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/8ebd8122-b9ad-4ccc-b4d7-8b7138b94875)

### Declaración de la clase: 

El código define una clase llamada Calculadora_UTN.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/cc3958a8-e7a5-490c-85a3-98f59107c4fd)

### Método principal (main): 

El método main es el punto de entrada del programa. Aquí se inicia la ejecución del programa.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/53d7b522-f40e-4eb6-b0ca-5b08a901baeb)

### Declaración de variables:

Se crea una instancia de la clase Scanner llamada entrada, que se utiliza para leer la entrada del usuario.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/d45bd151-b498-428e-a743-7a47be029076)

### Ciclo (while(true)): 

Se crea un ciclo utilizando la condición true. 

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/397776a7-cdf9-4782-a302-bbbebcd293d9)

Se llama al método mostrarMenu() para mostrar las opciones del menú al usuario.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/02d2f16c-2244-4539-a082-684baa914e63)

### Bloque try-catch:

Se utiliza un bloque try-catch para capturar cualquier excepción que pueda ocurrir durante la ejecución del código protegido. Si ocurre una excepción, se captura y se maneja en el bloque catch.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/ef6bc9a5-c7b6-45ee-9c9e-a2e97cac5c3a)

### Lectura de la operación:

Se lee la opción de operación ingresada por el usuario y se almacena en la variable operacion. La opción se convierte de cadena a entero utilizando el método parseInt() de la clase Integer.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/63cecdd2-0f56-4319-89b7-88e6ca02b3ed)

### Estructura de control (if-else):

Se utiliza una estructura de control if-else para verificar la opción seleccionada por el usuario. Si la opción es válida (entre 1 y 4), se llama al método ejecutarOPeracion() para realizar la operación correspondiente. Si la opción es 5, se imprime un mensaje de despedida y se utiliza break para salir del ciclo infinito. Si la opción no es válida, se imprime un mensaje de error.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/7b677faa-132c-487c-ac5f-e4e7a10dfeb7)

### Método mostrarMenu():

El método mostrarMenu() muestra las opciones del menú al usuario.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/1ef51f85-59c9-4a1f-b500-c7c7230ce690)

### Método ejecutarOPeracion():

El método ejecutarOPeracion() realiza la operación correspondiente según la opción seleccionada por el usuario. Se leen los operandos y se muestra el resultado de la operación.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/b201953d-2bb7-42e1-9c1b-abdf01ce4e57)


Este código implementa una calculadora simple en Java que permite al usuario seleccionar una operación aritmética y realizarla utilizando dos operandos. El programa se ejecuta en un ciclo hasta que el usuario elija la opción de salida.

## [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/semana9/Java/Semana9/Calculadora_UTN)


