`/user/{user-name}/checkin`

## Lectura

```
GET /user/{user-name}/checkin HTTP/1.1
Host: {HOST}
```

### Respuesta

```
HTTP/1.1 200 OK
{
  "time": [epoch] fecha de actualización
  "latitude": [number] Latitud
  "longitude": [number] Longitud
  "name": [string] Nombre del lugar
  "username": [string] Nombre de usuario
}
```

## Escritura

Este nodo solo puede ser accedido en modo escritura por el usuario al que pertenezca el nodo.

```
POST /user/{user-name}/checkin HTTP/1.1
Host: {HOST}

latitude=22.5&longitude=44.1&name=Casa+de+Juan
```

#### Parámetros
* `latitude`: [number/double] latitud
* `longitude`: [number/double] longitud
* `name`: [string] *opcional* Nombre del lugar

### Respuesta

```
HTTP/1.1 201 CREATED
{
  "success": true
}
```