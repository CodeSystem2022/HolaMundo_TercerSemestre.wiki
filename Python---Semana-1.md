
## Python - Semana 1

### Manejo de Excepciones:
El manejo de excepciones se refiere a la capacidad de un programa para detectar, capturar y manejar errores que ocurren durante la ejecución. En Python, esto se logra mediante el uso de bloques try-except. El bloque try contiene el código que puede generar una excepción, y el bloque except se utiliza para capturar y manejar las excepciones que se producen. Al utilizar el manejo de excepciones, puedes controlar cómo se manejan los errores y tomar medidas específicas según el tipo de excepción que se haya producido.

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/Semana1/manejo_excepciones.py)

### Procesamiento de excepciones:
El procesamiento de excepciones se refiere a las acciones que se realizan cuando una excepción es capturada por un bloque **except**. Esto puede incluir mostrar un mensaje de error al usuario, registrar el error en un archivo de registro, realizar acciones de limpieza o ejecutar un código alternativo para manejar la situación excepcional. El procesamiento de excepciones permite controlar y responder de manera adecuada a los errores que ocurren durante la ejecución del programa.

En Python consiste en una técnica que se utiliza para manejar situaciones excepcionales o errores durante la ejecución de un programa. Las excepciones son eventos que ocurren durante la ejecución de un programa y pueden interrumpir el flujo normal de ejecución.

Se realiza utilizando bloques **try** y **except** (como ya se mencionó). El bloque **try** se utiliza para envolver el código que podría generar una excepción, mientras que el bloque **except** se utiliza para manejar las excepciones que se produzcan.

Véase un ejemplo simple de código:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/f17cfd8b-8882-4dda-8f7e-c5395727620d)

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/Semana1/NumerosIgualesException.py)

### Procesar clases de excepción más específicas:
En Python, las excepciones están organizadas en jerarquías de clases. Al procesar clases de excepción más específicas, puedes capturar y manejar diferentes tipos de excepciones de manera individual. Esto te permite personalizar el manejo de cada tipo de excepción según tus necesidades. Puedes utilizar bloques **except** separados para capturar excepciones específicas y proporcionar un manejo diferenciado para cada una de ellas.

### Más de procedimientos de excepciones:
Cuando se producen múltiples excepciones en un bloque try, puedes manejarlas individualmente utilizando varios bloques except. Esto te permite especificar diferentes acciones de manejo de excepciones para cada tipo de excepción. Además, puedes incluir un bloque else después de los bloques except para especificar código que se ejecutará solo si no se producen excepciones. También puedes utilizar un bloque finally para asegurarte de que cierto código se ejecute, independientemente de si se captura o no una excepción.

### Bloques else y finally al manejar excepciones:
El bloque **else** se ejecuta solo si no se produce ninguna excepción en el bloque **try**. Se utiliza para especificar el código que debe ejecutarse cuando no hay errores. Por otro lado, el bloque **finally** se ejecuta siempre, haya o no excepciones. Se utiliza para especificar acciones que deben realizarse, como cerrar archivos o liberar recursos, independientemente de si se producen errores o no. Los bloques **else** y **finally** proporcionan flexibilidad adicional en el manejo de excepciones y te permiten controlar el flujo de tu programa de manera más precisa.

El bloque **else** se utiliza para especificar un código que se ejecutará si no se produjo ninguna excepción en el bloque **try**. Esto significa que el código dentro del bloque **else** solo se ejecutará si el código dentro del bloque **try** se ejecutó completamente sin lanzar ninguna excepción. 

A continuación, un ejemplo de código:

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/54b8dad5-73c2-4707-baf6-1dc449396369)

### [Ejemplo de código](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/blob/main/Python/semana2/manejo-archivos.py)

### Creación de clases de Exception personalizadas:
En Python, puedes crear tus propias clases de excepción personalizadas heredando de la clase base Exception. Esto te permite definir tus propias excepciones con comportamientos específicos y mensajes de error personalizados. Al crear clases de excepción personalizadas, puedes lanzarlas (levantarlas) en tu código cuando se produce una situación excepcional que requiere una respuesta específica. Esto ayuda a organizar y estructurar el manejo de excepciones en tu programa, proporcionando información más significativa sobre los errores que ocurren.

Un ejemplo de cómo crear una clase de excepción personalizada es el siguiente código:


![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/106494867/ac81a206-54db-4363-8deb-c3efaa1aac49)

¡Exactamente! En Python, puedes crear tus propias clases de excepción personalizadas heredando de la clase base Exception o de alguna de sus subclases. Al hacerlo, puedes definir comportamientos específicos y mensajes de error personalizados para tus excepciones.

Aquí se aprecia un ejemplo de cómo crear una clase de excepción personalizada:



_________________________________________________________________________________


class MiExcepcion(Exception): 
    def __init__(self, mensaje):
        self.mensaje = mensaje

    def __str__(self):
        return f"MiExcepcion: {self.mensaje}"

_________________________________________________________________
En este ejemplo, se ha creado la clase **MiExcepcion** que hereda de la clase base **Exception**. Se ha definido un método **__init__()** para inicializar la excepción con un mensaje y un método **__str__()** para proporcionar una representación en forma de cadena de la excepción.

Puede personalizarse aún más la clase de excepción agregando métodos y atributos adicionales según las necesidades del programador. Por ejemplo, puede agregarse métodos para obtener información adicional sobre la excepción o atributos para almacenar datos relevantes.

Una vez que se haya definido la clase de excepción personalizada, puede lanzarse en un código utilizando la instrucción **raise**. 


