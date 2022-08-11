# ConektaErrorResponse

Es el objeto por defecto para errores incluido dentro de la respuesta por defecto en [ConektaResponse<T>](https://github.com/conekta/ct-conekta-java/wiki/Conekta-Response) y util para manipular los errores de la payments-api de Conekta. 

### ConektaErrorResponse contiene los siguientes campos:
`   
    String object;
    String type;
    String message;
    String messageToPurchaser;
    String param;
    String code;
    String validationError;
    String logId;
    List<ConektaError> details;
`

### ConektaError posee los siguientes campos:
`
    String debugMessage;
    String message;
    String param;
    String code;
`