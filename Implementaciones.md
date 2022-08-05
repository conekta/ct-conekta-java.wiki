
Para realizar la inclusion de la libreria es necesario agregar al archivo .pom del proyecto la siguiente dependencia.

```xml
        <dependency>
            <groupId>conekta.io</groupId>
            <artifactId>ct-conekta-java</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
```

> Todas las implementación requieren instanciar el objeto **conekta.io.client.impl.CustomersClient** 

`CustomersClient customersClient = new CustomersClient();`




