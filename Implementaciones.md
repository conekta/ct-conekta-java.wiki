

> Todas las implementación requieren instanciar el objeto **conekta.io.client.impl.CustomersClient** 

`CustomersClient customersClient = new CustomersClient();`

# Crear Cliente

Para implementar un cliente se puede realizar de la siguiente forma:

    public Customer createCustomer(Customer customer) {

        try {
            Customer cus = customersClient.createCustomer(customer);
            return cus;
        } catch (Exception exp) {
            //TODO Manejo de la excepción a conveniencia
        }
        return null;
    }`

## Instrucciones para el uso del método **createCustomer**

1. Instancia un objeto de tipo **conekta.io.client.impl.CustomersClient**, este ya trae implementado características como las de credenciales y otros encabezados necesarios para el consumo del servicio de **conekta-api**.
2. Declarar un objeto de tipo **conekta.io.model.impl.Customer**, este objeto recibirá la respuesta del consumo del servicio de la creación del cliente.
3. Recibir un objeto de tipo **conekta.io.model.impl.Customer**, esta estructura facilita los datos requeridos por **conekta-api** para la creación de un customer.

## Nota
Manejo de la excepción, esto debido a que durante el consumo del servio podría generar ciertos errores en el momento de la ejecución, ya sea porque **conekta-api** esta fuera de servicio o por alguna inconsistencia en la data enviada

# Consultar Cliente

La consulta de cliente requiere como parámetro el identificador del cliente "customerId" de tipo String. y su funcion puede ser implementada de la siguiente manera:

```
   public Customer retrieveCustomer(String customerId) {
        try {
            Customer customer = customersClient.retrieveCustomer(customerId);
            return customer;
        } catch (Exception exp) {
            //TODO Mamejo de la expecion a conveniencia
        }
        return null;
   }
```

1. Instancia un objeto de tipo **conekta.io.client.impl.CustomersClient**, este ya trae implementado características como las de credenciales y otros encabezados necesarios para el consumo del servicio de **conekta-api**.
2. Declarar un objeto de tipo **conekta.io.model.impl.Customer**, este objeto recibirá la respuesta del consumo del servicio de la creación del cliente.
3. Recibir un objeto de tipo **conekta.io.model.impl.Customer**, esta estructura facilita los datos requeridos por **conekta-api** para la creación de un customer.
4. Enviar como parametro al metodo **retrieveCustomer** el id del customer que se requiere realizar la consulta
5. Manejo de la excepción, esto debido a que durante el consumo del servio podría generar ciertos errores en el momento de la ejecución, ya sea porque **conekta-api** esta fuera de servicio o por alguna inconsistencia en la data enviada