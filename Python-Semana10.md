 # Python Semana10

Este código muestra la implementación conceptual de una aplicación de registro de personas utilizando clases y métodos. A continuación, se explica el código por secciones:

## Importación de módulos:

from logger_base import log: Importa un objeto log del módulo logger_base. Este objeto se utiliza para registrar mensajes de registro.

## Definición de la clase Persona:

La clase Persona tiene un constructor __init__ que inicializa los atributos id_persona, nombre, apellido y email.
El método __str__ devuelve una representación en forma de cadena de la información de la persona.
Luego se definen los métodos getters y setters para los atributos de la clase utilizando decoradores @property y @<atributo>.setter.

## Uso de la clase Persona:

El bloque if __name__ == '__main__': se ejecuta cuando el archivo se ejecuta directamente y no se importa como un módulo.
Se crean instancias de la clase Persona y se registran los mensajes de depuración (debug) utilizando el objeto log.
Las instancias de Persona se crean con diferentes combinaciones de argumentos, demostrando el uso de valores predeterminados y asignación de valores por nombre.

## [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/semana10/Persona.py)

## Definición de la clase PersonaDAO:

La clase PersonaDAO representa un objeto de acceso a datos (DAO) para la clase Persona. Contiene métodos para realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en la base de datos.

Los métodos de la clase PersonaDAO incluyen seleccionar, insertar, actualizar y eliminar.

Cada método utiliza la clase Conexion para establecer una conexión con la base de datos, obtener un cursor y ejecutar consultas SQL.
Los resultados de las consultas se procesan y se devuelven o registran mensajes de registro.

## Uso de la clase PersonaDAO:

El bloque if __name__ == '__main__': muestra ejemplos de uso de los métodos de la clase PersonaDAO.
Algunos métodos están comentados para evitar modificaciones no deseadas en la base de datos.
Los mensajes de registro (debug) se registran para mostrar el resultado de las operaciones realizadas.

## [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/semana10/Persona_DAO.py)

## Definición de la clase Conexion:

- La clase Conexion maneja la conexión a la base de datos PostgreSQL.
- Utiliza el módulo psycopg2 para establecer y administrar la conexión mediante un pool de conexiones.
- Los atributos de la clase representan los detalles de la conexión, como el nombre de la base de datos, el nombre de usuario, la contraseña, el puerto y el host.
- El método obtenerConexion obtiene una conexión del pool y devuelve el objeto de conexión.
- El método obtenerCursor se debe implementar para obtener un cursor, pero está vacío en el código proporcionado.
- El método obtenerPool crea un nuevo pool de conexiones si no existe y lo devuelve.

## Uso de la clase Conexion:

El bloque if __name__ == '__main__': muestra un ejemplo de uso de la clase Conexion para obtener conexiones del pool.

Se obtienen varias conexiones utilizando el método obtenerConexion, y se registran mensajes de depuración (debug) para mostrar la obtención de las conexiones.

## [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/semana10/conexion.py)

## Definición del registro de registro (logger):

Se importa el módulo logging como log para realizar el registro de mensajes.

Se configura el registro con una configuración básica que establece el nivel de registro en DEBUG, un formato personalizado y dos controladores de registro: uno para escribir mensajes en un archivo de registro y otro para mostrar mensajes en la consola.

## Uso del registro de registro (logger):

El bloque if __name__ == '__main__': muestra ejemplos de registro de diferentes niveles (debug, info, warning, error y critical) utilizando el objeto log.

## [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/semana10/logger_base.py)

 Como se ha visto, Este código representa una implementación básica de un sistema de registro de personas utilizando clases para representar las entidades (Persona, PersonaDAO, Conexion) y el registro de mensajes para el seguimiento y depuración del programa. También se incluye una integración básica con una base de datos PostgreSQL para realizar operaciones CRUD en la tabla persona.



