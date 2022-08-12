La creacion de un cliente requiere un parametro de objeto `CustomerReq`, el mismo contiene los atributos necesarios para crear un cliente en el formato adecuado que lo solicita la api de conekta.

### Estructura CustomerReq:

<img width="459" alt="image" src="https://user-images.githubusercontent.com/14501704/184411196-3fe22772-9407-4cc3-9291-427102f8fb2e.png">

### Ejemplo uso createCustomer:

```java
    public ConektaResponse<Customer> createCustomer(CustomerReq customer){
        ConektaAuthenticator.getInstance();
        ConektaAuthenticator.setCredentials("key_test", "");
        return customersClient.createCustomer(customer);
    }
```
### Instrucciones para el uso del método:

Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

```customersClient.createCustomer(customer)``` genera un objeto ```ConektaResponse<Customer>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)