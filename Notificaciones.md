`/notification`

## Lectura (Pull)

```
GET /notification HTTP/1.1
Host: {HOST}
```

### Parámetros
Sin parametros

### Respuesta

```
HTTP/1.1 200 OK
{
  "notifications: [
    {
      "id": [string] id de la notificacion
      "type" : [string] Tipo de notificacion
      "time": [epoch] tiempo de la notificacion
      "data": {
         ...
      }
    }
    ...
  ]
}
```

El orden de la lista de mensajes es en `time` creciente. El primero de la lista es una notificacion cuyo `time` es mayor o igual al segundo y asi sucesivamente. Es decir, las notificaciones van de la más vieja a la más nueva.

El `type` representa el tipo de notificacion, el `data` representa la informacion.

Los `type`s posibles son:
* `message`: Para mensajes
* `ack`: Para arribo o lectura de mensajes
* `avatar`: Para cambio de avatar de los usuarios de tu lista de contactos
* `profile`: Para cambios en la informacion de perfil de los usuarios de tu lista de contactos
* `checkin`: Para cambios en de checkin de los usuarios de tu lista de contactos

#### `type=message`
```
{
  "id": [int] id de la notificacion
  "type" : "message"
  "time": [epoch] tiempo de la notificacion
  "data": {
    "id": [string] Identificador del mensaje
    "from": [string] Username de quien mandó el mensaje
    "time": [epoch] Fecha del mensaje
    "arrived": [epoch] Hora de cuando le llego al destino (o 0 si no llego)
    "read": [epoch] Hora de cuando fue leido (o 0 si no lo fue)
    "message": [string] Mensaje
    "file": [string] Url a un archivo relacionado con el mensaje
    "file_type": [string] MIME type del archivo
  }
}
```

El contenido de `data` es el mismo que el de un [[Mensaje|Usuarios Mensajes#respuesta]].

### `type=ack`
```
{
  "id": [int] id de la notificacion
  "type" : "ack"
  "time": [epoch] tiempo de la notificacion
  "data": {
    "id": [string] Identificador del mensaje
    "from": [string] Username de quien mandó el mensaje
    "time": [epoch] Fecha del mensaje
    "arrived": [epoch] Hora de cuando le llego al destino (o 0 si no llego)
    "read": [epoch] Hora de cuando fue leido (o 0 si no lo fue)
  }
}
```

### `type=avatar`
```
{
  "id": [int] id de la notificacion
  "type" : "avatar"
  "time": [epoch] tiempo de la notificacion
  "data": {
    "username": [string] Username del usuario que cambio su avatar
    "time": [epoch] Fecha del mensaje
  }
}
```

### `type=profile`
```
{
  "id": [int] id de la notificacion
  "type" : "profile"
  "time": [epoch] tiempo de la notificacion
  "data": {
    "username": [string] Username
    "nickname": [string] Nombre
    "online": [bool] Conectado / desconectado
    "last_activity": [epoch] fecha de última interacción con el servidor
    "status": {
      "time": [epoch] fecha de actualización
      "text": [string] Texto del estado
    }
  }
}
```

El contenido de `data` es el mismo que el de un [[Perfil|Usuarios Perfil#respuesta]].

### `type=checkin`
```
{
  "id": [int] id de la notificacion
  "type" : "checkin"
  "time": [epoch] tiempo de la notificacion
  "data": {
    "time": [epoch] fecha de actualización
    "latitude": [number] Latitud
    "longitude": [number] Longitud
    "name": [string] Nombre del lugar
    "username": [string] Nombre de usuario
  }
}
```

El contenido de `data` es el mismo que el de un [[Checkin|Usuarios Checkin#respuesta]].

## Lectura (Push)
Se implemento la posbilidad de usar notificaciones push con el protocolo [SSE (Server Sent Events)](https://html.spec.whatwg.org/#server-sent-events).

El cliente debe hacer un request a dicho nodo con el header http `Accept: text/event-stream`, de esta manera el servidor no cerrar&aacute; la conecci&oacute;n.

En un ppcio se mandaran todas las notificaciones no leidas hasta el momento. El formato es siempre la id de la notificaci&oacute;n y despu&eacute;s el json que representa la notificaci&oacute;n:

    id: <id-notificacion>
    data: <json notificacion>

    id: <id-notificacion>
    data: <json notificacion>

**Nota:** El json de la notificaci&oacute;n es el descripto en la anterior secci&oacute;n.

El servidor respondera con codigo de http `200 (Ok)`, y `Connection Type: text/event-stream`.

Adem&aacute;s, se utilizar&aacute; el header http `Last-Event-ID` para identificar cual es la &uacute;ltima notificaci&oacute;n leida. Este header es opcional, y si el cliente lo envia, el servidor hara un borrado de las notificaciones con id menor o igual. Las notificaciones no se borraran de otra manera que no sea mediante la reconnecci&oacute;n y envio de este header o mediante la forma explicada en la siguiente secci&oacute;n.

Por cada nueva notificaci&oacute;n el servidor enviar&aacute; un nuevo mensaje del tipo descripto en la connecci&oacute;n activa.

### Ejemplo con `curl`

Para especificar el header `Accept: text/event-stream`:

    curl -H "Accept: text/event-stream" http://<ip>:<port>/notification?access_token=<access_token>

Para especificar el header `Last-Event-ID: <id>`

    curl -H "Accept: text/event-stream" -H "Last-Event-ID: <id>" http://<ip>:<port>/notification?access_token=<access_token>

## Borrado (Delete)
Este nodo se usará para marcar que las notificaciones llegaron.

```
DELETE /notification?id=123456789 HTTP/1.1
Host: {HOST}

```

### Parámetros
* `id`: [string] Especifica hasta que notificacion se recibio (es incluyente).

### Respuesta

```
HTTP/1.1 200 OK
{
  "success": true
}
```