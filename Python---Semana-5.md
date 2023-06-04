## Python - Semana 5
 ## Registros en Python: Cargar archivo y actualizar varios registros.py con uso de update

Cuando hablamos de cargar un archivo y actualizar varios registros, nos referimos a la tarea de leer los datos almacenados en un archivo y aplicar modificaciones a ciertos registros dentro de esos datos.

La carga del archivo implica abrirlo y leer su contenido en la memoria de la computadora. Esto se puede lograr utilizando funciones o bibliotecas específicas según el formato del archivo, como open para archivos de texto plano, csv para archivos CSV, o bibliotecas específicas para otros formatos como Excel.

Una vez que los datos se han cargado, se puede realizar la actualización de los registros. Esto implica identificar los registros específicos que deseas modificar, ya sea mediante una comparación de sus valores o mediante algún otro criterio de selección. Por ejemplo, podrías buscar registros con un ID determinado o con un valor específico en una columna.

Una vez que se han identificado los registros a actualizar, puedes utilizar la función 'update' para aplicar los cambios necesarios. La implementación de esta función puede variar dependiendo del contexto en el que estés trabajando. Por ejemplo, si estás utilizando una base de datos, podrías ejecutar una consulta de actualización que modifique los valores de los registros. Si estás trabajando con un archivo, podrías sobrescribir los datos existentes con los valores actualizados.

Es importante tener en cuenta que la función 'update' es solo un concepto general que representa la acción de modificar registros. En la práctica, la implementación exacta de esta función puede variar dependiendo de la tecnología o el sistema que estés utilizando para almacenar y administrar los datos.

Después de realizar las actualizaciones, puedes guardar los cambios si es necesario. Esto implica escribir los datos actualizados en el archivo original o en un nuevo archivo, dependiendo de tus requerimientos.

En resumen, cargar un archivo y actualizar varios registros en Python involucra abrir el archivo, leer los datos, identificar los registros a modificar, aplicar los cambios utilizando la función 'update', y guardar los cambios si es necesario. La implementación precisa dependerá del formato del archivo y del sistema en el que estés trabajando.

### Actualizar varios registros.py

Para actualizar varios registros en Python, generalmente se necesita interactuar con una base de datos o algún tipo de almacenamiento persistente. A continuación, te mostraré un ejemplo de cómo actualizar varios registros en una base de datos utilizando la biblioteca sqlite3 incorporada en Python.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/aae22084-067c-4c43-bd80-9725a034bdce)

En este ejemplo, se asume que ya se cuenta con una base de datos SQLite existente llamada 'mi_base_de_datos.db' con una tabla llamada 'tabla'. La tabla debe tener las columnas 'nombre', 'apellido', 'email' e 'id' que coincidan con los datos que deseas actualizar.

La lista 'registros_actualizar' contiene los nuevos valores para los registros que se deben actualizar. Cada elemento de la lista es una tupla con los valores correspondientes para 'nombre', 'apellido', 'email' e 'id'. Luego, utilizamos un bucle 'for' para recorrer cada registro y ejecutar una instrucción 'UPDATE' en la base de datos para actualizar los valores.

Finalmente, se confirman los cambios utilizando 'conn.commit()' y se cierra la conexión a la base de datos con 'conn.close()'.

## [Ejemplo en código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/Semana%205/actualizar_varios_registros.py)

### Eliminar registros.py

Si se desea eliminar registros en Python, necesitarás acceder a una base de datos o un archivo donde se almacenen los registros. A continuación se mostrará ejemplos de cómo eliminar registros en diferentes escenarios.

## Eliminar registros de una base de datos SQLite utilizando el módulo sqlite3:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/e0ac686c-66b3-4106-a5f1-0089799398bf)

Reemplazar 'nombre_base_datos.db' con el nombre de tu base de datos y 'tabla' con el nombre de la tabla en la que deseas eliminar registros. Además, modifica 'condicion' con la condición que deben cumplir los registros que deseas eliminar.

## Eliminar registros de un archivo CSV:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/81badf3a-9d34-42dc-8ac7-458906586f39)


Reemplazar 'nombre_archivo.csv' con el nombre de tu archivo CSV y modifica la lista 'registros_a_eliminar' con los índices de los registros que deseas eliminar (considerando que el primer registro tiene índice 0).

Estos son solo ejemplos básicos de cómo eliminar registros en Python en diferentes contextos. La forma precisa de eliminar registros dependerá del tipo de base de datos o archivo con el que estés trabajando.

## [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/Semana%205/eliminar_registro.py)

## Conectarse a una base de datos PostgreSQL en Python

Para conectarse a una base de datos PostgreSQL en Python, puede utilizarse el **módulo psycopg2**. Una vez instalado, puede utilizarse el siguiente código como ejemplo para conectarte a PostgreSQL en Python:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/0a3ece3b-002c-4aca-803d-481d1b20802e)

Es preciso asegurarse de reemplazar los valores en conn_params con los correspondientes a tu configuración de PostgreSQL. Después de establecer la conexión, puede utilizarse el cursor para ejecutar consultas y obtener los resultados.

Será necesario recordar cerrar el cursor y la conexión una vez que se haya terminado de trabajar con la base de datos. Esto liberará los recursos correctamente.

Este es solo un ejemplo básico para conectarte a PostgreSQL. Dependiendo de los requerido en cada ocasión, es posible que deba ajustarse y ampliar el código para adaptarlo al caso específico.

## [Ejemplos de códigos](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Python/Semana%205)