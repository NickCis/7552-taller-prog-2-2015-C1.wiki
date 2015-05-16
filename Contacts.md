Nodo relacionado con el manejo de la lista de contactos. Desde aqui se podrá

## Agregar contactos
    POST /contacts HTTP/1.1
    Host: <HOST>

    users[]=username-1&users[]=username-2&users[]=username-3&users[]=username-4

### Parametros

* `user` : Array de `usernames` a agregar. Se deben especificar los `n` usuarios que se desen agregar a la lista de contactos.

> Cada campo `user` se refiere a nombres de usuario del sistema

### Respuesta _(Escritura)_

    HTTP/1.1 201 CREATED
    {
      "success": [ "username-1", "username-2"],
      "error": [ "username-3", "username-4"]
    }

> `success` es un array con todos los usuarios que se pudieron agregar a la lista
> `error` es un array con todos los usuarios que no se pudieron agregar (Es decir, usuarios que no existen)

## Obenter contactos _(Lectura)_
    GET /contacts HTTP/1.1
    Host: <HOST>

### Parámetros

No hay parámetros.

### Respuesta

    HTTP/1.1 200 OK
    {
      "contacts": [ 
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
        },
         ...
      ]
    }

> `contacts` es un array con todos los usuarios que se tengan en la lista de contactos. El contenido de cada JSON es el mismo que devuelve el endpoint [[/user/{user-name}/profile|Usuarios-Perfil]]

## Remover contactos _(Delete)_
    DELETE /contacts?users[]=username-1&users[]=username-2 HTTP/1.1
    Host: <HOST>

### Parámetros

* `user` : Array de `usernames` a agregar. Se deben especificar los `n` usuarios que se desen agregar a la lista de contactos.

> Cada campo `user` se refiere a nombres de usuario del sistema

### Respuesta

    HTTP/1.1 200 OK
    {
      "success": [ "username-1", "username-2"],
      "error": [ "username-3", "username-4"]
    }

> `success` es un array con todos los usuarios que se pudieron borrar a la lista
> `error` es un array con todos los usuarios que no se pudieron borrar (No los tenias en tu lista de contactos)