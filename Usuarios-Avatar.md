`/user/{user-name}/avatar`

## Lectura

```
GET /user/{user-name}/avatar HTTP/1.1
Host: {HOST}
```

### Retorno

```
HTTP/1.1 200 OK
{IMAGEN}
```

## Escritura

Este nodo solo puede ser accedido en modo escritura por el usuario al que pertenezca el nodo. La imágen se debera mandar en `POST` usando `multipart/form-data`.

> **TODO:** Limitaciones de tamaño y formato de imágen.

```
POST /user/{user-name}/avatar HTTP/1.1
Host: {HOST}
```

### Parámetros
* `avatar`: Imágen a usar de avatar

### Respuesta

```
HTTP/1.1 201 CREATED
{
  "success": true
}
```

#### Ejemplo
Se puede probar el upload de imagenes utilizando la herramienta `curl` de la terminal de linux:

    curl -v -F avatar=@<imagen> <server>:<port>/user/<usuario>/avatar?access_token=<access_token>