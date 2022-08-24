La obtencion de un webhook a partir de un webhookId , el mismo devuelve los atributos de un webhook segun la api de Conekta.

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

### Ejemplo uso retrieveWebhook:

```java
    public ConektaResponse<Webhook> retrieveWebhook(String webhookId) {
        this.authenticator();
        return webhooksClient.retrieveWebhook(webhookId);
    }
```
### Instrucciones para el uso del método:

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

```webhooksClient.retrieveWebhook(webhookId)``` genera un objeto ```ConektaResponse<Webhook>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)