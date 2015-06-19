`/user/{user-name}/messages`

## Lectura

```
GET /user/{user-name}/messages HTTP/1.1
Host: {HOST}
```

### Parámetros
* `limit`: [number] *opcional* Cantidad máxima de mensajes a recibir (Defecto: `20`)
* `last_id`: [string] *opcional* Traer mensajes anteriores al identificador especificado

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
      "arrived": [epoch] Hora de cuando le llego al destino (o 0 si no llego)
      "read": [epoch] Hora de cuando fue leido (o 0 si no lo fue)
      "message": [string] Mensaje
      "file": [string] Url a un archivo relacionado con el mensaje
      "file_type": [string] MIME type del archivo
    }
    ...
  ]
}
```

El orden de la lista de mensajes es en `time` decreciente. El primero de la lista es un mensaje cuyo `time` es menor o igual al segundo y asi sucesivamente. Es decir, los mensajes van del más nuevo al más viejo.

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

# ACK (read / arrived)

## Arrived
`/user/{user-name}/messages/arrived`

Marca un mensaje como si llego a destino.

```
POST /user/{user-name}/messages/arrived HTTP/1.1
Host: {HOST}

id[]={message-id}&id[]={message-id}
```

### Parámetros
* `id[]`: [Array de string] Ids de mensaje

### Respuesta
```
HTTP/1.1 201 CREATED
{
  "messages": [
     {
        "id": [string] Id mensaje
        "arrived": [epoch] tiempo en que el fue recibido
     }, ...
  ]
}
```

## Read
`/user/{user-name}/messages/read`

Marca un mensaje como si fue leido. Esto marca automaticamente que el mensaje fue leido.

```
POST /user/{user-name}/messages/read HTTP/1.1
Host: {HOST}

id[]={message-id}&id[]={message-id}
```

### Parámetros
* `id[]`: [Array de string] Ids de mensaje

### Respuesta
```
HTTP/1.1 201 CREATED
{
  "messages": [
     {
        "id": [string] Id mensaje
        "arrived": [epoch] tiempo en que el fue recibido
        "read": [epoch] tiempo en que el fue leido
     }, ...
  ]
}
```
