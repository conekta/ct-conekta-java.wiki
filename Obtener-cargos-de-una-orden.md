### Funcionamiento:

La consulta de cargos de una orden se realiza a una orden previamente creada y que tenga cargos asignados. Por este motivo es necesario enviar el parámetro `orderId`, y al tratarse de una lista de cargos en su respuesta este puede ser paginado, por esta razón se incluye un parámetro de tipo Query Param con el nombre **next**.

### Parametros requeridos:

`orderId`: El `id` de  la orden a la que se requiere consultar sus cargos asignados en formato `String`

### Ejemplo:

```java

    public ResponseEntity<String> getOrderCharges(@PathVariable String orderId, @RequestParam(required = false) String next) {
        ConektaAuthenticator.getInstance();
        ConektaAuthenticator.setCredentials("key_test", "");
        ConektaResponse<PaginatedConektaObject<Charge>> outputCharges = orderService.getOrderCharges(orderId, next);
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

```orderClient.getOrderCharges(orderId)``` genera un objeto ```ConektaResponse<PaginatedConektaObject<Charge>>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response), la particularidad del objeto es que este es de tipo **conekta.io.model.submodel.Charge** paginado