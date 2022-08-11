La consulta de cliente requiere como parámetro el identificador del cliente "customerId" de tipo String. y su funcion puede ser implementada de la siguiente manera:

```java
    public ConektaResponse<PaginatedConektaObject<Webhook>> getCustomerEvents(String customerId, String next) {
        ConektaAuthenticator.getInstance();
        ConektaAuthenticator.setCredentials("key_jJxGAybdv1sjN7S6QSaDFw", "");
        return customersClient.getCustomerWebhooks(customerId, next);
    }
```
# Instrucciones para el uso del método:

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_jJxGAybdv1sjN7S6QSaDFw", "");
```

```customerClient.getCustomerWebhooks(customerId, next)``` genera un objeto ```ConektaResponse<PaginatedConektaObject<Webhook>>```, donde customerId es el id del usuario del que se quieren buscar los webhooks y next es el nombre del id de la lista a partir del cual se quiere paginar, en caso de ser la primera pagina enviar null.