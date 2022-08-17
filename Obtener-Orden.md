La consulta de Order requiere como parámetro el identificador de la orden "orderId" de tipo String y su funcion puede ser implementada de la siguiente manera:

```    
    public ConektaResponse<Order> retrieveCustomer(String customerId) {
        ConektaAuthenticator.getInstance();
        ConektaAuthenticator.setCredentials("key_test", "");
        return customersClient.retrieveOrder(orderId);
    }
```

Pre-requisitos:

Setear variables de autenticacion previamente con los metodos:

```
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

Respuesta
customersClient.retrieveOrder(orderId) genera un objeto ConektaResponse<Order>, el mismo se encuentra explicado en la pagina de [ConektaResponse](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)