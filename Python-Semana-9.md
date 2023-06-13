# Python Semana 9

El código proporcionado contiene varias clases y métodos relacionados con el acceso a datos y la manipulación de objetos de tipo Persona. A continuación, se explica cada parte del código:

## Clase Persona:

La clase Persona representa un objeto de tipo persona con sus atributos (id_persona, nombre, apellido, email).
Los atributos se inicializan en el constructor __init__.
El método __str__ devuelve una representación en cadena de la instancia de la persona.

## Métodos Getters and Setters:

Los métodos @property y @<atributo>.setter se utilizan para definir los getters y setters de los atributos de la clase Persona.
Por ejemplo, el método id_persona(self) es un getter para el atributo id_persona, y id_persona(self, id_persona) es el setter para ese atributo.

## Pruebas de la clase Persona:
Se crean instancias de la clase Persona (persona1, persona2, persona3) utilizando diferentes formas de inicialización.
Se utiliza el objeto log para imprimir mensajes de depuración (log.debug).
Se muestra por consola la representación en cadena de las instancias de Persona.

## Clase PersonaDAO:
La clase PersonaDAO implementa las operaciones CRUD (create, read, update, delete) para la tabla persona en una base de datos.
Los atributos de clase _SELECCIONAR, _INSERTAR, _ACTUALIZAR, _ELIMINAR representan las consultas SQL para las operaciones.
El método seleccionar(cls) se encarga de realizar la consulta de selección de todas las personas en la base de datos y devuelve una lista de objetos Persona.
Dentro de seleccionar(cls), se utiliza la clase Conexion para establecer la conexión con la base de datos y obtener un cursor para ejecutar la consulta.
## Clase Conexion:
La clase Conexion se encarga de establecer la conexión con la base de datos y obtener un cursor para ejecutar consultas.
Los atributos de clase _DATABASE, _USERNAME, _PASSWORD, _DB_PORT, _HOST representan los datos necesarios para establecer la conexión.
Los métodos de clase obtenerConexion() y obtenerCursor() se encargan de obtener la conexión y el cursor respectivamente.
Dentro de estos métodos, se utiliza el módulo psycopg2 para establecer la conexión con la base de datos PostgreSQL.
El objeto log se utiliza para imprimir mensajes de depuración y errores relacionados con la conexión.

## Prueba de errores de la clase Conexion:

Se realiza una prueba de errores para la clase Conexion llamando a los métodos obtenerConexion() y obtenerCursor().
Configuración del logging:
Se realiza una configuración básica del módulo logging para imprimir mensajes de depuración en un archivo de registro (capa_datos.log) y en la consola.
Se definen diferentes niveles de registro (DEBUG, INFO, WARNING, ERROR, CRITICAL) y el formato de los mensajes de registro.

## [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/semana9/Python/semana9)

Para cerrar, el código presenta una implementación básica de acceso a datos y manipulación de objetos utilizando clases en Python. La clase Persona representa una entidad persona, la clase PersonaDAO proporciona métodos para realizar operaciones CRUD en la base de datos y la clase Conexion se encarga de establecer la conexión con la base de datos. Además, se utiliza el módulo logging para imprimir mensajes de depuración y errores.






