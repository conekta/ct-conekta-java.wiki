
Para realizar la inclusion de la libreria es necesario agregar al archivo pom.xml del proyecto la siguiente dependencia.

```xml
        <dependency>
            <groupId>conekta.io</groupId>
            <artifactId>ct-conekta-java</artifactId>
            <version>3.0.2</version>
        </dependency>
```

> Todas las implementación de clientes requieren instanciar el cliente del modelo determinado, por ejemplo para Customers: **conekta.io.client.impl.CustomersClient** 

`CustomersClient customersClient = new CustomersClient();`




