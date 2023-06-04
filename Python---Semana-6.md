## Python - Semana 6
### Transacciones en Python
En Python, puede realizarse transacciones utilizando bases de datos relacionales y la funcionalidad de manejo de transacciones proporcionada por los controladores o módulos de acceso a la base de datos. A continuación, se expone un ejemplo básico de cómo realizar transacciones en Python utilizando el módulo sqlite3, que es un módulo incorporado para trabajar con la base de datos SQLite.

Aquí está un ejemplo:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/a574ca07-0bcc-4e91-bab1-58e8675ff7eb)


En este ejemplo, primero nos conectamos a la base de datos utilizando sqlite3.connect(). Luego, creamos un cursor para ejecutar las consultas y actualizaciones en la base de datos.

Dentro del bloque 'try', iniciamos una transacción utilizando conn.begin(). A continuación, ejecutamos las consultas o actualizaciones que queremos incluir en la transacción utilizando cursor.execute(). Si todas las consultas se ejecutan sin errores, confirmamos la transacción con conn.commit(), lo que guarda los cambios en la base de datos.

### [Ejemplo en códigos](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Python/Semana%206)

Si ocurre algún error durante la transacción, como una violación de restricción o un error de sintaxis en una consulta, utilizamos conn.rollback() para deshacer los cambios realizados durante la transacción y revertir la base de datos al estado anterior.

Finalmente, cerramos la conexión con conn.close().

El enfoque para manejar transacciones puede variar dependiendo de la base de datos y el controlador utilizado. Asegúrate de consultar la documentación específica de la base de datos o el controlador que estés utilizando para obtener más detalles sobre cómo manejar transacciones en Python.







