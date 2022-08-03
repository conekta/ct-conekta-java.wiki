Para eliminar un cliente se puede realizar de la siguiente forma:

```java
    public Customer deleteCustomer(String customerId) {
        try {
            Customer customer = customersClient.deleteCustomer(customerId);
            return customer;
        } catch (Exception exp) {
            //TODO Mamejo de la expecion a conveniencia
        }
        return null;
    }
```

# Instrucciones para el uso del método **deleteCustomer**

1. Instancia un objeto de tipo **conekta.io.client.impl.CustomersClient**, este ya trae implementado características como las de credenciales y otros encabezados necesarios para el consumo del servicio de **conekta-api**.

2. Declarar un objeto de tipo **conekta.io.model.impl.Customer**, este objeto recibirá la respuesta del consumo del servicio de la creación del cliente.

3. Recibir una variable de tipo String, que indica el id del cliente que se desea eliminar.

4. Recibir un objeto de tipo **conekta.io.model.impl.Customer**, esta estructura facilita los datos requeridos por conekta-api para la creación de un customer
> Este objeto que retorna tienen la particularidad que en sus atributos retornara uno con nombre de **delete** que estará seteado en **true** si la operación fue correcta.

# Nota
Manejo de la excepción, esto debido a que durante el consumo del servio podría generar ciertos errores en el momento de la ejecución, ya sea porque conekta-api esta fuera de servicio o por alguna inconsistencia en la data enviada
