`/notification`

## Lectura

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
  }
}
```

El contenido de `data` es el mismo que el de un [[Checkin|Usuarios Checkin#respuesta]].

## Escritura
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