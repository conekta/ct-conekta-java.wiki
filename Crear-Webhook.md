La creacion de un webhook requiere un parametro de objeto `Webhook`, el mismo contiene los atributos necesarios para crear un webhook en el formato adecuado que lo solicita la api de conekta.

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

### Ejemplo uso createWebhook:

```java
    public ConektaResponse<Webhook> createWebhook(Webhook webhook) {
        this.authenticator();
        return webhooksClient.createWebhook(webhook);
    }
```
### Instrucciones para el uso del método:

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

```webhooksClient.createWebhook(webhook)``` genera un objeto ```ConektaResponse<Webhook>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)