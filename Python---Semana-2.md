Python - Semana 2
### Manejo de archivos (segunda parte)
En Python, el manejo de archivos se refiere a la capacidad de leer y escribir archivos en el sistema de archivos del ordenador. La clase principal para manejar archivos en Python es la clase File, que proporciona métodos para interactuar con los archivos.

### Instrucción **'with'** y 'open'
La instrucción **with** se utiliza comúnmente en Python para trabajar con recursos externos, como archivos. El bloque **with** se encarga automáticamente de la apertura y cierre adecuados del archivo, incluso si se produce una excepción durante el proceso. Proporciona una forma más segura y conveniente de trabajar con archivos, evitando errores comunes como olvidar cerrar el archivo.

Aquí se observa un ejemplo de cómo usar **with** para leer un archivo en Python:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/6b7aaeee-006d-4376-9467-844de7702018)


En este ejemplo, se abre el archivo llamado "archivo.txt" en modo de lectura ('r') utilizando la función **open()**. La variable archivo representa el objeto de archivo devuelto por open(). Luego, se lee el contenido completo del archivo utilizando el método **read()**, y se almacena en la variable contenido. Finalmente, se imprime el contenido del archivo.

El bloque **with** asegura que el archivo se cierre automáticamente al finalizar el bloque, sin importar si ocurrió alguna excepción durante el proceso de lectura.

Es importante tener en cuenta que existen diferentes modos de apertura de archivos en Python, como:

'r': modo de lectura (read). Abre el archivo para lectura. El archivo debe existir previamente.
'w': modo de escritura (write). Abre el archivo para escritura. Si el archivo no existe, se crea. Si ya existe, se sobrescribe.
'a': modo de anexar (append). Abre el archivo para escritura, pero los nuevos datos se agregan al final del archivo. Si el archivo no existe, se crea.
'x': modo exclusivo (exclusive). Abre el archivo para escritura, pero solo si el archivo no existe. Si el archivo ya existe, se produce un error.
'b': modo binario (binary). Abre el archivo en modo binario en lugar de modo de texto.

## [Ejemplo de código con 'open' para leer archivos](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/semana2/leer-archivo.py)

Puede combinarse los modos utilizando diferentes letras, por ejemplo, 'rb' para abrir un archivo en modo binario de solo lectura.

## [Ejemplo en código sobre manejo de archivos] (https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/commit/318be1ebaba383d7cfb784171c9861bf6c4e00eb)

Esto permite comprender la utilidad del **manejo de archivos**, el uso de **with** y **cómo leer archivos** en Python.
