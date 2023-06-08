# Python - Semana 8

El código se divide en tres partes relacionadas pero distintas. Se explica cada una de ellas de manera conceptual:

##  Clase de conexión a la base de datos:
Esta parte del código define una clase llamada "Conexion" que se encarga de establecer una conexión con una base de datos utilizando el módulo "psycopg2" de Python. Los atributos de la clase representan los detalles de la conexión, como el nombre de la base de datos, el nombre de usuario, la contraseña, el puerto y el host. La clase tiene dos métodos principales:

- obtenerConexion(): Este método estático devuelve una conexión a la base de datos. Si la conexión aún no se ha establecido, intenta establecerla utilizando los detalles de conexión proporcionados. Si se produce algún error, se registra un mensaje de error y se finaliza el programa.
- obtenerCursor(): Este método estático devuelve un cursor de base de datos, que se utiliza para ejecutar consultas en la base de datos. Si el cursor no se ha creado previamente, se obtiene una conexión llamando al método obtenerConexion(). Si se produce algún error, se registra un mensaje de error y se finaliza el programa.
### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/semana8/Python/Semana%208/conexion.py)

## Configuración del registro (logging):

En esta parte del código, se importa el módulo logging como log y se realiza una configuración básica para el registro de eventos. Se define el nivel de registro como DEBUG y se especifica el formato de los mensajes de registro. Además, se agregan dos controladores (handlers) al registro: uno para escribir los mensajes de registro en un archivo de registro llamado "capa_datos.log" y otro para mostrar los mensajes en la consola. Después de la configuración, se registran varios mensajes de ejemplo con diferentes niveles de registro (DEBUG, INFO, WARNING, ERROR, CRITICAL).

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/semana8/Python/Semana%208/logger_base.py)

##  Clase Persona:
En esta parte del código, se define una clase llamada "Persona" que representa a una persona con atributos como ID, nombre, apellido y correo electrónico. La clase incluye métodos especiales, como __init__ (método de inicialización) y __str__ (método de representación de cadena). También se definen métodos getters y setters para acceder y modificar los atributos de la clase. Al final del código, se crean instancias de la clase "Persona" y se registran en el registro los detalles de estas instancias.

En resumen, el código proporcionado establece una conexión a una base de datos utilizando la clase "Conexion", configura el registro de eventos utilizando el módulo logging y define una clase "Persona" con atributos y métodos relacionados con una persona. El registro se utiliza para mostrar mensajes de depuración, información, advertencia, error y críticos relacionados con la conexión a la base de datos y las instancias de la clase "Persona".

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/semana8/Python/Semana%208/Persona.py)