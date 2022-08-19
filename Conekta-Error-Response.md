# ConektaErrorResponse

Es el objeto por defecto para errores incluido dentro de la respuesta por defecto en [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response) y util para manipular los errores de la payments-api de Conekta. 

### ConektaErrorResponse contiene los siguientes campos:

![image](https://user-images.githubusercontent.com/14501704/184258291-3fb86dcf-ecdc-4a96-b171-08e9cb221c2b.png)

### ConektaError posee los siguientes campos:

![image](https://user-images.githubusercontent.com/14501704/184258312-0b414e21-ebb9-42e5-88fb-e731c92fc019.png)

### Ejemplo:

```JSON
{
    "details": [
        {
            "debug_message": "The \"customer_info attribute email\" is missing.",
            "message": "El parametro email\" es requerido.",
            "param": "customer_info.email",
            "code": "conekta.errors.parameter_validation.customer_info.email.missing"
        },
        {
            "debug_message": "The \"customer_info attribute name\" is missing.",
            "message": "El parametro name\" es requerido.",
            "param": "customer_info.name",
            "code": "conekta.errors.parameter_validation.customer_info.name.missing"
        },
        {
            "debug_message": "The \"customer_info attribute phone\" is missing.",
            "message": "El parametro phone\" es requerido.",
            "param": "customer_info.phone",
            "code": "conekta.errors.parameter_validation.customer_info.phone.missing"
        }
    ],
    "object": "error",
    "type": "parameter_validation_error",
    "log_id": "62ffc8359e9c317ac2e47945"
}
```