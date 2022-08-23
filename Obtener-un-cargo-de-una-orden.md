### Funcionamiento:

La consulta de un cargo de una orden se realiza a una orden previamente creada y que tenga cargos asignados. Por este motivo es necesario enviar los parámetros `orderId` y `chargeId`, Este retonará un objeto de tipo **conekta.io.model.submodel.Charge**.

### Parametros requeridos:

`orderId`: El `id` de  la orden a la que se requiere consultar su cargo asignado en formato `String`
`chargeId`: El `id` del cargo a la que se requiere consultar su cargo asignado en formato `String`

### Ejemplo:

```java

    public ResponseEntity<String> getOrderCharge(@PathVariable String orderId, @PathVariable String chargeId) {
        ConektaResponse<Charge> outputCharges = orderService.getOrderCharge(orderId, chargeId);
        return ResponseEntity.status(outputCharges.getStatusCode()).body(outputCharges.getResponse().body());
    }

```

### Pre-requisito

Setear variables de autenticación previamente con los métodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

### Respuesta

```orderClient.getOrderCharge(orderId, chargeId)``` genera un objeto ```ConektaResponse<Charge>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response), la particularidad del objeto es que este es de tipo **conekta.io.model.submodel.Charge**.