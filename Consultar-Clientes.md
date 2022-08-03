Para implementar un cliente se puede realizar de la siguiente forma:
```java
    public PaginatedConektaObject<Customer> getCustomers(String next) {
        try {
            return customersClient.getCustomers(next);
        } catch (Exception exp) {
            exp.toString();
        }
        return null;
    }
```

# Instrucciones para el uso del método **getCustomers**

Instancia un objeto de tipo conekta.io.client.impl.CustomersClient, este ya trae implementado características como las de credenciales y otros encabezados necesarios para el consumo del servicio de conekta-api.
Declarar un objeto de tipo conekta.io.model.impl.Customer, este objeto recibirá la respuesta del consumo del servicio de la creación del cliente.
Recibir un objeto de tipo conekta.io.model.impl.Customer, esta estructura facilita los datos requeridos por conekta-api para la creación de un customer.

# Nota
Manejo de la excepción, esto debido a que durante el consumo del servio podría generar ciertos errores en el momento de la ejecución, ya sea porque conekta-api esta fuera de servicio o por alguna inconsistencia en la data enviada

