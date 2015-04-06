`/user/{user-name}/messages`

## Lectura

```
GET /user/{user-name}/messages HTTP/1.1
Host: {HOST}
```

### Parámetros
* `limit`: [number] *opcional* Cantidad máxima de mensajes a recibir (Defecto: `20`)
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

El orden de la lista de mensajes es en `time` creciente. El primero de la lista es un mensaje cuyo `time` es mayor o igual al segundo y asi sucesivamente. Es decir, los mensajes van del más nuevo al más viejo.

**Nota:** `file` y `file_type` son opcionales, podrian no estar en algunos o en todos los mensajes.

## Escritura
Este nodo se usará para enviar mensajes al usuario.

```
POST /user/{user-name}/messages HTTP/1.1
Host: {HOST}

message=este+es+un+lindo+mensaje&random_id=456789411254785
```

Cuando se envien archivos binarios, se deberá mandar en `POST` usando `multipart/form-data`

> **TODO:** Definir limitaciones de los archivos

### Parámetros
* `message`: [string] Mensaje a enviar
* `random_id`: [string] Identificador aleatorio usado para prevenir el reenvio de mensajes.
* `file`: [binary] *opcional* Archivo a enviar
* `file_type`: [string] *opcional* MIME type del archivo enviado

### Respuesta

```
HTTP/1.1 201 CREATED
{
  "id": [string] Identificador del mensaje
  "time": [epoch] Fecha del mensaje
}
```