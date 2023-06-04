## Python - Semana 5
 ## Registros en Python

### Actualizar varios registros.py

Para actualizar varios registros en Python, generalmente se necesita interactuar con una base de datos o algún tipo de almacenamiento persistente. A continuación, te mostraré un ejemplo de cómo actualizar varios registros en una base de datos utilizando la biblioteca sqlite3 incorporada en Python.

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/aae22084-067c-4c43-bd80-9725a034bdce)

En este ejemplo, se asume que ya se cuenta con una base de datos SQLite existente llamada 'mi_base_de_datos.db' con una tabla llamada 'tabla'. La tabla debe tener las columnas 'nombre', 'apellido', 'email' e 'id' que coincidan con los datos que deseas actualizar.

La lista 'registros_actualizar' contiene los nuevos valores para los registros que se deben actualizar. Cada elemento de la lista es una tupla con los valores correspondientes para 'nombre', 'apellido', 'email' e 'id'. Luego, utilizamos un bucle 'for' para recorrer cada registro y ejecutar una instrucción 'UPDATE' en la base de datos para actualizar los valores.

Finalmente, se confirman los cambios utilizando 'conn.commit()' y se cierra la conexión a la base de datos con 'conn.close()'.

### [Ejemplo en código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/Semana%205/actualizar_varios_registros.py)