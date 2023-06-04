### Python - Semana 4

## Consulta y creación de BD en Python

En Python, puedes utilizar varios sistemas de gestión de bases de datos (SGBD) para crear y consultar bases de datos. Uno de los SGBD más populares es SQLite, que es una base de datos ligera y de fácil integración con Python. A continuación, se muestra cómo crear y consultar una base de datos SQLite en Python:

1. Importar el módulo sqlite3 para trabajar con SQLite en Python:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/e89fbc41-4419-4408-9acf-7547d2e660af)

2. Conectar con la base de datos utilizando la función 'connect()'. Si la base de datos no existe, se creará automáticamente:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/1afba7bc-afd9-46c4-90c7-36a58a8c46b4)

3. Crear un cursor para ejecutar comandos SQL:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/5f37f8b8-32cd-4606-ae25-1e4033fd9a8a)

4. Crear una tabla en la base de datos utilizando el método 'execute()':

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/698e55bd-781f-414d-a259-86f0156a392b)

En el ejemplo anterior, se crea una tabla llamada "usuarios" con tres columnas: "id", "nombre" y "edad".

5. Insertar datos en la tabla utilizando la sentencia 'INSERT':

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/965b7d6c-29a8-48a6-be96-ad98ca7aab37)

6. Guarda los cambios utilizando el método 'commit()':

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/44e46431-f8a0-40e1-99d1-65a00393e4d5)

7. Realiza consultas en la base de datos utilizando la sentencia 'SELECT':

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/94409457-29a3-4871-8a0c-4a4cd71c4f87)

En el ejemplo anterior, se seleccionan todos los registros de la tabla "usuarios" y se imprime cada fila.

8. Cierra la conexión con la base de datos cuando hayas terminado:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/e0dc236b-6313-4c6a-ac18-536bd464f114)

Estos son solo los conceptos básicos para crear y consultar una base de datos en Python utilizando SQLite. Hay muchas más operaciones y consultas que puedes realizar, como actualizar registros, eliminar registros, filtrar resultados, entre otros. 

## [Ejemplo en código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Python/Semana4)





