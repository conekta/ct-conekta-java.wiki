La actualizacion del cliente requiere dos parametros, el cliente que se va a actualizar y el objeto con el/los campos a actualizar.

### Ejemplo de update:

```java
    public ConektaResponse<Customer> updateCustomer(String customerId, Customer customer) {
        ConektaAuthenticator.getInstance();
        ConektaAuthenticator.setCredentials("key_test", "");
        return customersClient.updateCustomer(customerId, customer);
    }
```

### Instrucciones para el uso del método **updateCustomer**

1. Setear variables de autenticacion previamente con los metodos:

```java
   ConektaAuthenticator.getInstance();
   ConektaAuthenticator.setCredentials("key_test", "");
```

2. ```customersClient.updateCustomer(customerId, customer)``` genera un objeto ```ConektaResponse<Customer>```, el mismo se encuentra explicado en la pagina de [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response)

3. El objeto `Customer` con campos a actualizar puede poseer uno o mas de todos estos campos:

![image](https://user-images.githubusercontent.com/14501704/184422035-d448b863-6ccb-4c91-b381-1ebd26a5df3c.png)

4. Recibir una variable de tipo String donde indique el id del cliente que se requiere modificar