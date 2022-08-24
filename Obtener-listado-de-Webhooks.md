Devuelve un objeto paginado de los webhooks existentes. Para paginar se itera a partir del ID del ultimo elemento mostrado, ese id debe figurar en el atributo next para traer los siguientes a partir de esa iteracion.

### Estructura Webhook:

```
    private String url;
    private String status;
    private List<String> subscribedEvents;
    private Boolean synchronous;
    private Boolean productionEnabled;
    private Boolean developmentEnabled;
    private Boolean deleted;
```

### Ejemplo uso getWebhooks:

```java
    public ConektaResponse<PaginatedConektaObject<Webhook>> getWebhooks(String next) {
        this.authenticator();
        return webhooksClient.getWebhooks(next);
    }
```
### Instrucciones para el uso del método:

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

```webhooksClient.getWebhooks(next)``` genera un objeto ```ConektaResponse<PaginatedConektaObject<Webhook>>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)