Para implementar la creación de una orden se puede realizar de la siguiente forma:

```java
    public Order createOrder(OrderReq orderReq) {

        try {
            Order ord = ordersClient.createOrder(orderReq);
            return ord;
        } catch (Exception exp) {
            exp.toString();
        }
        return null;
    }
```

# Instrucciones para el uso del método **createOrder**

1. Instancia un objeto de tipo **conekta.io.client.impl.OrdersClient**, este ya trae implementado características como las de credenciales y otros encabezados necesarios para el consumo del servicio de **conekta-api**.

2. Declarar un objeto de tipo **conekta.io.model.impl.Customer**, este objeto recibirá la respuesta del consumo del servicio de la creación del cliente.

3. Recibir un objeto de tipo **cconekta.io.model.response.Order**, esta estructura facilita los datos requeridos por **conekta-api** para la creación de un customer.

4. El resultado de invocar el método **createOrder** retornará en un objeto de tipo **conekta.io.model.request.OrderReq** el cual contiene todos los atributos de la entidad Orden propuesto por conekta.

# Nota

Manejo de la excepción, esto debido a que durante el consumo del servio podría generar ciertos errores en el momento de la ejecución, ya sea porque **conekta-api** esta fuera de servicio o por alguna inconsistencia en la data enviada