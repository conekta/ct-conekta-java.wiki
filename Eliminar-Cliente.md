### Funcionamiento:

La eliminación de clientes funciona de manera lógica y es un borrado total, es decir, un nuevo campo `deleted=true` aparecerá en las propiedades del customer eliminado y no será posible ejercer operaciones con el mismo.

### Parametros requeridos:

`customerId`: la `id` del customer a eliminar en formato `String`

### Ejemplo:

```java
    public ConektaResponse<Customer> deleteCustomer(String customerId) {
        ConektaAuthenticator.getInstance();
        ConektaAuthenticator.setCredentials("key_test", "");
        return customersClient.deleteCustomer(customerId);
    }
```

### Pre-requisito

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

### Respuesta

```customersClient.deleteCustomer(customerId)``` genera un objeto ```ConektaResponse<Customer>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response), la particularidad del objeto customer generado es que tiene el campo `deleted=true`.