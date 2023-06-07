# Java: semana 8
## JavaBeans
Un Java Bean, o simplemente Bean, es una clase simple en Java que cumple con ciertas normas con los nombres de sus propiedades y métodos. Es un componente que nos permite encapsular el contenido, con la finalidad de otorgarle una mejor estructura. Que además permite la reutilización de código mediante una estructura sencilla.

Se aconseja que cumple condiciones como:
* Constructor sin argumentos
* Atributos privados
* Getters y Setters de todos los atributos
* Puede implementar Serializable
* Requieren una anotación o crear un fichero .xml donde se detalle que es un Bean

Mediante estos JavaBeans, desarrollamos nuestro modelo de objetos (o modelo de dominio) para la aplicación. Nuestros POJOS realmente son Beans siempre y que añadamos una anotación que indique que dicho POJO es un Bean.

## Excepciones:
En Java, cuando se produce un error en un método "se lanza" un objeto Throwable. Cualquier método que haya llamado al mismo puede "capturar la excepción" y tomar las medidas que se estimen oportunas. Tras capturar esa excepción, el programa continúa en el punto donde se captura la excepción, por lo que nunca más tendríamos que preocuparnos de "diseñar" códigos de error.
<p align="center">
  <img width="460" height="300" src="https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/111799490/c808e60a-d64f-4b9f-8549-a46ac8f7a4ea">
</p>


 ### Throwable
Clase base que representa todo lo que se puede "lanzar" en Java
 #### Error
Subclase de Throwable que indica problemas graves en una aplicación, como memoria agotada
 #### Exception
Exception y sus subclases indican situaciones que una aplicación debería tratar de forma razonable. Tiene dos tipos:
 * RuntimeException : Errores del programar, como una división por cero
 * IOException: Errores que no puede evitar el programar, generalmente relacionados con la entrada o salida del programa

### Try, catch y finally
Mediante estos JavaBeans, desarrollamos nuestro modelo de objetos (o modelo de dominio) para la aplicación. Nuestros POJOS realmente son Beans siempre y que añadamos una anotación que indique que dicho POJO es un Bean

Sintaxis:
try {

} catch ( Exception error) {

} finally {

}


### Throw
Se utiliza para lanzar objetos de tipo Throwable. Cuando se lanza una excepción:

* Se sale del bloque de código
* Si hay un catch asociado se ejecuta

![image](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/assets/111799490/e69c912b-d7bd-4531-8411-ec72ed486c44)


### [Código de ejemplo](https://github.com/CodeSystem2022/HolaMundo_TercerSemestre/tree/semana8/Java/Semana8)