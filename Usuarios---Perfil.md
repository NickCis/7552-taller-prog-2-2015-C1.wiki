`/user/{user-name}/profile`

## Lectura

```
GET /user/{user-name}/profile HTTP/1.1
Host: {HOST}
```

### Respuesta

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

## Escritura
Este nodo solo puede ser accedido en modo escritura por el usuario al que pertenezca el nodo.

```
POST /user/{user-name}/profile HTTP/1.1
Host: {HOST}

nickname=apodo&status=mi+estado
```

### Parámetros
* `nickname`: [string] *opcional* Apodo a usar
* `online`: [bool] *opcional* `true` para conectado, `false` para desconectado
* `status`: [string] *opcional* Estado del usuario

### Respuesta

```
HTTP/1.1 201 CREATED
{
  "success": true
}
```