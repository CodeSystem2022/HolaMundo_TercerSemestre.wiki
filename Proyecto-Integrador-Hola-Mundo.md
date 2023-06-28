<h1 align="center">Proyecto Integrador Hola mundo</h1>

Nuestro Proyecto Integrador consiste en un programa de gestión de ventas que utiliza módulos y archivos separados para organizar las funcionalidades. El archivo principal (main.py) controla el flujo del programa, mientras que los otros archivos y módulos contienen las clases, atributos y métodos necesarios para realizar consultas a la base de datos, realizar operaciones y mostrar resultados en la interfaz de usuario.

## **Video explicativo del código de nuestro trabajo final**

A continuación, se adjunta el link del video con la explicación del programa en profundidad:

### [Link del Proyecto Integrador](https://drive.google.com/file/d/1IdhbQ1IC0SWzLUoB_OhoYF7xJNIqMB4t/view?usp=sharing) 
  
## **Explicación de nuestro código**

### main.py:

En primer lugar, se importan los siguientes módulos y archivos: operaciones del paquete database, baseDatos del paquete database, constantes del paquete static, y todas las funciones y clases del paquete app.

En segundo lugar, se define una función main que contiene un bucle while que se ejecuta hasta que se realicen tres intentos de inicio de sesión o se inicie sesión correctamente. En cada iteración del bucle, se solicita al usuario que ingrese el nombre de usuario y la contraseña.

Si se inicia sesión correctamente, se establece una conexión a la base de datos y se llama a la función menu del módulo app pasando la conexión de la base de datos como argumento.

Si no se inicia sesión correctamente, se muestra un mensaje de error y se pregunta al usuario si desea volver a intentarlo. Si el usuario elige volver a intentarlo, se incrementa el contador de intentos y continúa el bucle. Si el usuario elige no volver a intentarlo, se rompe el bucle y finaliza el programa.

Al final, se llama a la función main si el script se ejecuta como el archivo principal.

### [Código: main.py](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/trabajo_final/main.py)

### baseDatos.py:

Este archivo se encarga de establecer la conexión con la base de datos PostgreSQL y cerrar la conexión cuando es necesario.

Funciones:
- conectar(): Esta función establece la conexión con la base de datos PostgreSQL utilizando los parámetros de conexión especificados (usuario, contraseña, host, puerto, base de datos). Retorna el objeto de conexión.
- cerrar_conexion(conexion): Esta función recibe el objeto de conexión como parámetro y lo cierra, terminando la conexión con la base de datos.

### [Código: baseDatos.py](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/trabajo_final/database/baseDatos.py)

### operaciones.py:

Este archivo contiene las funciones que realizan operaciones en la base de datos, como consultas y procesamiento de resultados.

Funciones:

- primeraFuncion(bd): Realiza una consulta a la base de datos para obtener el total de ventas por zona. Imprime los resultados en una tabla utilizando la librería PrettyTable.
- segundaFuncion(bd): Realiza una consulta a la base de datos para obtener el total de vendedores. Imprime los resultados en una tabla utilizando la librería PrettyTable.
- terceraFuncion(bd): Realiza una consulta a la base de datos para obtener las ventas de un vendedor específico. Imprime los resultados en una tabla utilizando la librería PrettyTable.
- cuartaFuncion(bd): Realiza una consulta a la base de datos para obtener el total de ventas realizadas por un vendedor específico. Imprime el resultado en pantalla.
- quintaFuncion(bd): Realiza una consulta a la base de datos para obtener el vendedor que ha realizado el mayor número de ventas. Imprime el resultado en pantalla.
- sextaFuncion(bd): Realiza una consulta a la base de datos para obtener las ventas realizadas en una fecha específica. Imprime los resultados en una tabla utilizando la librería PrettyTable.

### [Código: operaciones.py](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/trabajo_final/database/operaciones.py)

### constantes.py:

Este archivo contiene constantes utilizadas en el programa, como mensajes, consultas SQL y opciones de menú.

Constantes:

- MENU: Contiene el texto del menú de opciones que se muestra al usuario.
- BIENVENIDA: Contiene el mensaje de bienvenida al sistema.
- ERROR: Contiene el mensaje de error que se muestra al usuario en caso de seleccionar una opción incorrecta.
- TOTAL_VENTAS: Consulta SQL para obtener el total de ventas por zona.
- TOTAL_VENDEDORES: Consulta SQL para obtener el total de vendedores.
- INPUT_ID_USER: Mensaje que solicita al usuario ingresar el ID de un vendedor.
- VENTAS_VENDEDOR: Consulta SQL para obtener las ventas de un vendedor específico.
- MAYOR_VENTA: Consulta SQL para obtener el vendedor con la mayor cantidad de ventas.

### [Código: constantes.py](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/trabajo_final/static/constantes.py)

### login.py:

Este archivo contiene funciones relacionadas con el inicio de sesión del usuario.

Funciones:

- login(): Solicita al usuario que ingrese su nombre de usuario y contraseña. Luego, llama a la función iniciar_sesion() del archivo usuario.py para verificar las credenciales del usuario.
- establecer_usuario(nombre_usuario, contraseña): Almacena el nombre de usuario y la contraseña proporcionados en variables globales.

### [Código: login.py](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/trabajo_final/app/login.py)

### usuario.py:

Este archivo define la clase Usuario que representa a un usuario y contiene métodos relacionados con la autenticación.

Clase:

- Usuario: Contiene métodos para verificar las credenciales del usuario y obtener el nombre de usuario actualmente establecido.

### [Código: usuario.py](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/trabajo_final/app/usuario.py)

### funciones.py:

Este archivo contiene la función menu() que muestra el menú de opciones y gestiona la interacción con el usuario.

Funciones:

menu(): Muestra el menú de opciones al usuario y solicita su selección. Luego, llama a la función correspondiente según la opción elegida.

### [Código: funciones.py](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/trabajo_final/app/funciones.py)

## Base de datos

La base de datos utilizada es PostgreSQL, sobre la cual el módulo psycopg2 es importado y utilizado para establecer la conexión.

Se han generados 3 tablas en la base de datos (venta, vendedor y zona), sobre las cuales se realizan consultas que involucran a las mismas en las funciones del módulo operaciones.

Se utilizan claves primarias y claves foráneas para establecer relaciones entre las tablas. Por ejemplo, en las consultas de las funciones terceraFuncion y cuartaFuncion, se utilizan declaraciones INNER JOIN para unir las tablas venta y vendedor utilizando las claves foráneas venta.id_vendedor y vendedor.id.

Las consultas SQL utilizadas en las funciones del módulo operaciones extraen datos de las tablas y realizan cálculos o filtros específicos. En este sentido, hay consultas que obtienen el total de ventas por zona, el total de vendedores, las ventas de un vendedor específico, etc.

A continuación se observan las tablas generadas: 

![WhatsApp Image 2023-06-27 at 10 28 11 AM](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/c011db50-9a5c-4a3d-88dc-9611a7493bb1)
<figcaption>Ventas</figcaption> 

![vend1](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/df593a26-8ce3-42fc-86d4-6ac3ca6dac64)
<figcaption>Vendedor</figcaption>

![zona1](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/92409193/605bed26-4623-4950-b064-d88531ab13e9)
<figcaption>Zona</figcaption>

## Vista de la base de datos: 

### [backupWindows.sql](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/trabajo_final/backupsSQL/backupWindows.sql)

### [backupUbuntu.sql](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/trabajo_final/backupsSQL/backupUbuntu.sql)



    
