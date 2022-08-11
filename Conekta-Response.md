# ConektaResponse<T>

La librería tiene un objeto de respuesta predeterminado adaptable a los tipos de respuesta que se solicitan.

### ConektaResponse<T> consta de:

1. `HttpResponse<String> response` es la respuesta original del request HTTP, con todos los atributos de una HttpResponse<String> de java.net

2. `int statusCode` es el acceso rapido al código de estado de la respuesta.

3. `T data` es el acceso rápido al objeto de respuesta, ya parseado a un objeto de modelo correspondiente a **T**, en caso de que sea positiva.

3. `ConektaErrorResponse error` es el objeto de error, si lo hubiese, con el mapeo correspondiente. Para mas info sobre objetos de error, ir al siguiente [LINK](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Error-Response).