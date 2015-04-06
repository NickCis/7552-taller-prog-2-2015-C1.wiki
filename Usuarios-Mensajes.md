`/user/{user-name}/messages`

## Lectura

```
GET /user/{user-name}/messages HTTP/1.1
Host: {HOST}
```

### Parámetros
* `limit`: [number] *opcional* Cantidad máxima de mensajes a recibir
* `last_id`: [string] *opcional* Traer mensajes anteriores al identificador especificado
* `last_time`: [epoch] *opcional* Traer mensajes anteriores al tiempo especificado 
* `find_message`: [string] *opcional* Buscar mensajes que contengan esta cadena de texto

### Respuesta

```
HTTP/1.1 200 OK
{
  "next": [string] Link a siguientes mensajes,
  "messages: [
    {
      "id": [string] Identificador del mensaje
      "from": [string] Username de quien mandó el mensaje
      "time": [epoch] Fecha del mensaje
      "arrived": [bool] Verdadero si el mensaje llegó a destino
      "read": [bool] Verdadero si el mensaje fue leido
      "message": [string] Mensaje
      "file": [string] Url a un archivo relacionado con el mensaje
      "file_type": [string] MIME type del archivo
    }
    ...
  ]
}
```
**Nota:** `file` y `file_type` son opcionales, podrian no estar en algunos o en todos los mensajes.

## Escritura

### Parámetros
* `avatar`: Imágen a usar de avatar

### Respuesta

```
HTTP/1.1 201 CREATED
{
  "success": true
}
```