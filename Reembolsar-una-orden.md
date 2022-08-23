Para implementar el reembolso de una orden se puede realizar de la siguiente forma:

```java
    public ConektaResponse<Order> refundOrder(String orderId, OrderRefundReq orderRefundReq) {
        this.athenticator();
        return ordersClient.refundOrder(orderId, orderRefundReq);
    }
```

# Instrucciones para el uso del método **updateOrder**

1. Instancia un objeto de tipo **conekta.io.client.impl.OrdersClient**, este ya trae implementado características como las de credenciales y otros encabezados necesarios para el consumo del servicio de **conekta-api**.

2. Declarar un objeto de entrada de tipo **conekta.io.model.request.OrderRefundReq**, este objeto contendrá todos los atributos que se requieran para reembolsar una determinada orden (Como en el ejemplo el **amount**).

**Ejemplo**

```json
   {
       "amount": 10,
       "reason": "requested_by_client"
   }
```



3. Recibir un objeto de tipo **conekta.io.client.ConektaResponse**, y este a su vez recibe en su parámetro un objeto de tipo **conekta.io.model.response.Order**, esta estructura facilita los datos requeridos por **conekta-api** para la actualización de una orden.

4. El resultado de invocar el método **refundOrder** retornará en un objeto de tipo **ConektaResponse<Order>** el cual contiene todos los atributos de la entidad Orden propuesto por conekta.

# Nota

Para acceder a los atributos del objeto **conekta.io.model.response.Order** es necesario invocar el método getData() disponible en el envoltorio **conekta.io.client.ConektaResponse** 

**Ejemplo:**

```java
    ConektaResponse<Order> order = ordersClient.refundOrder(orderId, orderRefundReq); 
   ...
   order.getData().getCustomerInfo().getName()
```

