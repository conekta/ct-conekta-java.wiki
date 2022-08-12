# ConektaResponse<T>

Con el objetivo de poder aprender facilmente y manipular la librería de forma intuitiva, se desarrollo un objeto con un tipo generico de respuesta predeterminado para todas las request. El mismo contiene el manejo de errores para poder capturar el mensaje de error de la API de Conekta.


### ConektaResponse<T> consta de:

1. `HttpResponse<String> response` es la respuesta original del request HTTP, con todos los atributos de una HttpResponse<String> de java.net

2. `int statusCode` es el acceso rapido al código de estado de la respuesta.

3. `T data` es el acceso rápido al objeto de respuesta, ya parseado a un objeto de modelo correspondiente a **T**, en caso de que sea positiva.

4. `ConektaErrorResponse error` es el objeto de error, si lo hubiese, con el mapeo correspondiente. Para mas info sobre objetos de error, ir al siguiente [LINK](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Error-Response).


### Ejemplo de uso en un GetMapping de Spring boot:

![image](https://user-images.githubusercontent.com/14501704/184416342-85062fce-45d9-46b5-9a0b-49bf60d54947.png)


### Incorporacion de builder para la creacion de una response:

![image](https://user-images.githubusercontent.com/14501704/184416935-9318c92f-21ae-45e2-bc25-cd8da2be10e2.png)


