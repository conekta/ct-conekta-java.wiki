La consulta de payments de un cliente requiere como parámetro el identificador del cliente "customerId" de tipo String. y su funcion puede ser implementada de la siguiente manera:

```java
    public ConektaResponse<PaginatedConektaObject<PaymentSource>> getCustomerPaymentSources(String customerId, String next) {
        ConektaAuthenticator.getInstance();
        ConektaAuthenticator.setCredentials("key_test", "");
        return customersClient.getCustomerPaymentSources(customerId, next);
    }
```
# Instrucciones para el uso del método:

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

```customerClient.getCustomerPaymentSources(customerId, next)``` genera un objeto ```ConektaResponse<PaginatedConektaObject<PaymentSource>>```, donde customerId es el id del usuario del que se quieren buscar los webhooks y next es el nombre del id de la lista a partir del cual se quiere paginar, en caso de ser la primera pagina enviar null.