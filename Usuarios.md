Desde este nodo y sus subnodos se realizaran todas las acciones relacionadas con los usuarios, ya sea, pedido de estado, envio de mensajes.

Subnodos:
* `/user/{user-name}`: Nodo que representa a un usuario.
* `/user/me`: Nodo que representa al usuario conectado, es un alias, a `/user/{user-name}`.

''Nota:'' Todas las llamadas requieren de su `access_token` correspondiente!.

# `/user/{user-name}`

## Perfil: `/user/{user-name}/profile

### Lectura

```
GET /user/{user-name}/profile HTTP/1.1
Host: {HOST}
```

#### Retorno

```
HTTP/1.1 200 OK
{
  "username": [string] Username
  "nickname": [string] Nombre
  "online": [bool] Conectado / desconectado
  "status": {
    "time": [epoch] fecha de actualizacion
    "text": [string] Texto del estado
  }
}
```

## Avatar: `/user/{user-name}/avatar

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