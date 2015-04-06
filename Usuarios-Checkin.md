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