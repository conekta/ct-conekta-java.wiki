La consulta de clientes puede ser implementada de la siguiente manera y puede o no traer un objeto de tipo `String` llamado `next` que corresponde al paginado, en el caso de venir vacio es interpretado como `null` y trae la primera pagina, de lo contrario trae la pagina correspondiente a los customers que siguen a la `ID` del customer indicado en `next`

```java
    public ConektaResponse<PaginatedConektaObject<Customer>> getCustomers(String next) {
        this.authenticate();
        return customersClient.getCustomers(next);
    }
```
### Pre-requisito

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

### Respuesta

```customersClient.customersClient.getCustomers(next)``` genera un objeto ```ConektaResponse<PaginatedConektaObject<Customer>>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)