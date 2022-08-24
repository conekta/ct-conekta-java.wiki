La actualizacion de un webhook requiere un parametro de objeto `Webhook`, y uno del tipo String webhookId, dando como resultado el nuevo objeto de webhook actualizado segun los valores alterados en el objeto Webhook de entrada.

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

### Ejemplo uso updateWebhook:

```java
    public ConektaResponse<Webhook> updateWebhook(String webhookId, Webhook webhook) {
        this.authenticator();
        return webhooksClient.updateWebhook(webhookId, webhook);
    }
```
### Instrucciones para el uso del método:

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

```webhooksClient.updateWebhook(webhookId, webhook)``` genera un objeto ```ConektaResponse<Webhook>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)