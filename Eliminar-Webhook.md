Eliminacion lógica de un webhook, devuelve el mismo objeto pero con el campo `deleted = true`. Conekta Api utiliza este campo para que no se puedan hacer mas operaciones con el webhook eliminado. Requiere un parametro del tipo string que representa la id del webhook a eliminar.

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

### Ejemplo uso deleteWebhook:

```java
    public ConektaResponse<Webhook> deleteWebhook(String webhookId) {
        this.authenticator();
        return webhooksClient.deleteWebhook(webhookId);
    }
```
### Instrucciones para el uso del método:

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

```webhooksClient.deleteWebhook(webhookId)``` genera un objeto ```ConektaResponse<Webhook>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)