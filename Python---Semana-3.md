# Python - Semana 3
En el contexto de Python, "servicio" y "dominio" son términos que pueden referirse a diferentes conceptos. A continuación, te proporcionaré una explicación para cada uno de ellos:

## Servicio en Python:
En Python, un servicio generalmente se refiere a una funcionalidad o conjunto de funcionalidades que se proporcionan a través de una interfaz específica. Puede ser un servicio web, un servicio de bases de datos, un servicio de mensajería, entre otros. Un servicio puede ser desarrollado en Python utilizando diferentes frameworks y bibliotecas según el tipo de servicio que se desee crear. Por ejemplo, Flask o Django son frameworks populares para construir servicios web en Python.

*Ejemplo de servicio en Python utilizando Flask (servicio web):*

> > > ![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/cc235f16-6d1d-4a3e-93b5-dc6184bcb54b)

En este ejemplo, estamos utilizando el framework Flask para crear un servicio web básico. Cuando se accede a la ruta "/api/hola" a través de un navegador o una solicitud HTTP, el servicio responde con un mensaje JSON.

## [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Python/Semana3/servicio)

## Dominio en Python:
En el contexto de Python, el término "dominio" puede referirse a dos conceptos diferentes:

> ### *  Dominio como parte de una dirección web (URL):

> En este caso, el dominio es la parte de una dirección web que identifica una ubicación específica en Internet. Por ejemplo, en "[www.ejemplo.com](http://www.ejemplo.com/)", "ejemplo.com" es el dominio. En Python, puede utilizarse bibliotecas como urllib.parse para manipular direcciones web y extraer información como el dominio de una URL.

> ### *  Dominio como concepto de desarrollo de software:

> En este sentido, el dominio se refiere a un área temática o campo de conocimiento específico en el que se desarrolla una aplicación o sistema. Por ejemplo, si estás creando una aplicación de gestión de inventario, el dominio puede estar relacionado con la gestión de productos, pedidos, proveedores, etc. En este contexto, "dominio" se refiere a las reglas y lógica específicas de un problema en particular. Para desarrollar software en un dominio específico, es común utilizar conceptos como modelos de dominio, objetos de dominio y servicios relacionados con ese dominio.

*Ejemplo de dominio:*

> > > ![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/3e36ab2c-0f27-4df9-852b-8a031a665e54)

En este ejemplo, estamos creando un dominio relacionado con la gestión de productos. Tenemos una clase "Producto" que representa un producto con nombre y precio, y una clase "Inventario" que tiene una lista de productos y métodos para agregar productos y obtener el precio total de los productos en el inventario. Luego, utilizamos el dominio creando una instancia de la clase "Inventario", agregamos productos y obtenemos el precio total del inventario.

Estos ejemplos te dan una idea de cómo se pueden implementar un servicio y un dominio en Python. Por supuesto, estos son solo ejemplos básicos para ilustrar los conceptos, y en aplicaciones más complejas, los servicios y dominios pueden ser mucho más sofisticados.

## [Ejemplo de código para 'dominio'](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/main/Python/Semana3/dominio)