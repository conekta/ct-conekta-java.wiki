La consulta de cliente requiere como parámetro el identificador del cliente "customerId" de tipo String. y su funcion puede ser implementada de la siguiente manera:

```java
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
# Instrucciones para el uso del método retrieveCustomer

1. Instancia un objeto de tipo **conekta.io.client.impl.CustomersClient**, este ya trae implementado características como las de credenciales y otros encabezados necesarios para el consumo del servicio de **conekta-api**.
2. Declarar un objeto de tipo **conekta.io.model.impl.Customer**, este objeto recibirá la respuesta del consumo del servicio de la creación del cliente.
3. Recibir un objeto de tipo **conekta.io.model.impl.Customer**, esta estructura facilita los datos requeridos por **conekta-api** para la creación de un customer.
4. Enviar como parámetro al método **retrieveCustomer** el id del customer que se requiere realizar la consulta

# Nota

5. Manejo de la excepción, esto debido a que durante el consumo del servio podría generar ciertos errores en el momento de la ejecución, ya sea porque **conekta-api** esta fuera de servicio o por alguna inconsistencia en la data enviada