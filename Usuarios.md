Desde este nodo y sus subnodos se realizaran todas las acciones relacionadas con los usuarios, ya sea, pedido de estado, envio de mensajes.

Subnodos:
* `/user/{user-name}`: Nodo que representa a un usuario.
* `/user/me`: Nodo que representa al usuario conectado, es un alias, a `/user/{user-name}`.

''Nota:'' Todas las llamadas requieren de su `access_token` correspondiente!.

## Perfil

`/user/{user-name}/profile`

### Lectura

```
GET /user/{user-name}/profile HTTP/1.1
Host: {HOST}
```

#### Respuesta

```
HTTP/1.1 200 OK
{
  "username": [string] Username
  "nickname": [string] Nombre
  "online": [bool] Conectado / desconectado
  "last_activity": [epoch] fecha de última interacción con el servidor
  "status": {
    "time": [epoch] fecha de actualización
    "text": [string] Texto del estado
  }
  "checkin": {
    "time": [epoch] fecha de actualización
    "latitude": [number] Latitud
    "longitude": [number] Longitud
    "name": [string] Nombre del lugar
  }
}
```

### Escritura
Este nodo solo puede ser accedido en modo escritura por el usuario al que pertenezca el nodo.

```
POST /user/{user-name}/profile HTTP/1.1
Host: {HOST}

nickname=apodo&status=mi+estado
```

#### Parámetros
* `nickname`: [string] *opcional* Apodo a usar
* `online`: [bool] *opcional* `true` para conectado, `false` para desconectado
* `status`: [string] *opcional* Estado del usuario

#### Respuesta

```
HTTP/1.1 201 CREATED
{
  "success": true
}
```

## Avatar

`/user/{user-name}/avatar`

### Lectura

```
GET /user/{user-name}/avatar HTTP/1.1
Host: {HOST}
```

#### Retorno

```
HTTP/1.1 200 OK
{IMAGEN}
```

### Escritura

Este nodo solo puede ser accedido en modo escritura por el usuario al que pertenezca el nodo. La imágen se debera mandar en `POST` usando `multipart/form-data`. **TODO:** Limitaciones de tamaño y formato de imágen.

#### Parámetros
* `avatar`: Imágen a usar de avatar

#### Respuesta

```
HTTP/1.1 201 CREATED
{
  "success": true
}
```

## Checkin
`/user/{user-name}/checkin`

### Lectura

```
GET /user/{user-name}/checkin HTTP/1.1
Host: {HOST}
```

#### Retorno

```
HTTP/1.1 200 OK
{
  "time": [epoch] fecha de actualización
  "latitude": [number] Latitud
  "longitude": [number] Longitud
  "name": [string] Nombre del lugar
}
```

### Escritura

Este nodo solo puede ser accedido en modo escritura por el usuario al que pertenezca el nodo.

#### Parámetros
* `latitude`: [number] latitud
* `longitude`: [number] longitud
* `name`: [string] *opcional* Nombre del lugar

#### Respuesta

```
HTTP/1.1 201 CREATED
{
  "success": true
}
```