Los pedidos hechos a la API pueden resultar en diferentes respuestas de error. Aca se describe la lista de valores de error a esperar.

## Códigos de estado de HTTP

Las respuestas a la API devolverán los siguientes codigos de estado para informar errores:

* `400`: Cuando se hace un pedido a la API y los parametros especificados no cumplen las precondiciones pedidas.
* `401`: Cuando se intenta acceder a contenido que requiere autenticación sin suministrar un ´access_token´ o con uno inválido.
* `403`: Cuando se intenta acceder a contenido que el usuario del ´access_token´ sumistrado no puede ver.
* `404`: Cuando se intenta acceder a contenido que no existe.
* `405`: Cuando se hace un pedido a un endpoint con un metodo de HTTP que no corresponde. Por ej: le pedi a un endpoint por `GET` y este no lo implementa.
* `500`: Error interno del servidor, cualquier tipo de problema que es ageno a los datos del cliente y es causa de problemas internos del servidor.

## Respuestas de error

     {
       "error": {
         "message": [string] Mensaje describiendo el error para el desarrollador, 
         "code": [number] Código de error,
         "error_user_msg": [string] Mensaje de error para el usuario
       }
     }

### Códigos de error