La consulta de listado de ordenes no requiere parametros y su función puede ser implementada de la siguiente manera:

```java    
    public ConektaResponse<PaginatedConektaObject<Order>> getOrders(String next) {
        ConektaAuthenticator.getInstance();
        ConektaAuthenticator.setCredentials("key_test", "");
        return ResponseEntity.status(outputCharges.getStatusCode()).body(outputCharges.getResponse().body());
        return ordersClient.getOrders(next);
    }
```

Pre-requisitos:

Setear variables de autenticación previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

Respuesta
customersClient.getOrders() genera un objeto ConektaResponse<PaginatedConektaObject<Order>>, el mismo se encuentra explicado en la pagina de [ConektaResponse](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)