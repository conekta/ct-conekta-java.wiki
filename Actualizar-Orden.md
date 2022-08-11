Para implementar la actualización de una orden se puede realizar de la siguiente forma:

```java
    public ConektaResponse<Order> updateOrder(String orderId, OrderReq orderReq) {
        this.athenticator();
        return ordersClient.updateOrder(orderId, orderReq);
    }
```

# Instrucciones para el uso del método **createOrder**

1. Instancia un objeto de tipo **conekta.io.client.impl.OrdersClient**, este ya trae implementado características como las de credenciales y otros encabezados necesarios para el consumo del servicio de **conekta-api**.

2. Declarar un objeto de entrada de tipo **conekta.io.model.request.OrderReq**, este objeto contendrá todos los atributos que se requieran actualizar en una determinada orden (Como en el ejemplo el **orderId**).

3. Recibir un objeto de tipo **conekta.io.client.ConektaResponse**, y este a su vez recibe en su parámetro un objeto de tipo **conekta.io.model.response.Order**, esta estructura facilita los datos requeridos por **conekta-api** para la actualización de una orden.

4. El resultado de invocar el método **updateOrder** retornará en un objeto de tipo **ConektaResponse<Order>** el cual contiene todos los atributos de la entidad Orden propuesto por conekta.

# Nota

Para acceder a los atributos del objeto **conekta.io.model.response.Order** es necesario invocar el método getData() disponible en el envoltorio **conekta.io.client.ConektaResponse** 

**Ejemplo:**

```java
    ConektaResponse<Order> order = ordersClient.updateOrder(orderId, orderReq); 
   ...
   order.getData().getCustomerInfo().getName()
```

