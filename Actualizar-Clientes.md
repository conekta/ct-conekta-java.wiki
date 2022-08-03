Para implementar la actualización de un cliente se puede realizar de la siguiente forma:

```java
    public Customer updateCustomer(String customerId, Customer customer) {
        try {
            Customer customers = customersClient.updateCustomer(customerId, customer);
            return customers;
        } catch (Exception exp) {
            //TODO Mamejo de la expecion a conveniencia
        }
        return null;
    }
```

# Instrucciones para el uso del método **updateCustomer**

1. Instancia un objeto de tipo **conekta.io.client.impl.CustomersClient**, este ya trae implementado características como las de credenciales y otros encabezados necesarios para el consumo del servicio de **conekta-api**.

2. Declarar un objeto de tipo **conekta.io.model.impl.Customer**, este objeto recibirá la respuesta del consumo del servicio de la creación del cliente.

3. Recibir un objeto de tipo **conekta.io.model.impl.Customer**, esta estructura facilita los datos requeridos por **conekta-api** para la creación de un customer.
> Para este caso solo bastaría con incluir el atributo que se desea modificar

4. Recibir una variable de tipo Sting donde indique el id del cliente que se requiere modificar

# Nota

Manejo de la excepción, esto debido a que durante el consumo del servio podría generar ciertos errores en el momento de la ejecución, ya sea porque conekta-api esta fuera de servicio o por alguna inconsistencia en la data enviada