La consulta de cliente requiere como parámetro el identificador del cliente "customerId" de tipo String y su funcion puede ser implementada de la siguiente manera:

```java
    public ConektaResponse<Customer> retrieveCustomer(String customerId) {
        ConektaAuthenticator.getInstance();
        ConektaAuthenticator.setCredentials("key_test", "");
        return customersClient.retrieveCustomer(customerId);
    }
```
### Pre-requisito

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

### Respuesta

```customersClient.retrieveCustomer(customerId)``` genera un objeto ```ConektaResponse<Customer>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)