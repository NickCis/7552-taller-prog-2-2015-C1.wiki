Nodo relacionado con el registro de un usuario al sistema.

## Registro
    POST /singup HTTP/1.1
    Host: <HOST>

    user=username&pass=password

### Parametros

* `user` : Nombre de usuario
* `pass` : Contraseña

### Respuesta

    HTTP/1.1 201 CREATED
    {
      "success": true
    }