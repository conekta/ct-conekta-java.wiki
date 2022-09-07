La autenticación es el proceso en el cual se autoriza a hacer uso de los servicios expuesto por [Conekta](https://conekta.com/) identificando así el cliente que realiza los procesos.

# Requisitos

* Estar registrado como cliente en [Conekta](https://conekta.com/) 
* Generar API KEY ya sea de pruebas o productiva el el panel de Conekta

Para la autenticación se siguiere usar lo siguiente

# Ejemplo:

```java

    // key generated using conekta-panel
    @Value("${API_KEY}")
    private String apiKey;

    private void authenticator() {
        ConektaAuthenticator.getInstance();
        ConektaAuthenticator.setCredentials(this.apiKey, "");
    }
```
