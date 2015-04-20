Nodo relacionado con el registro de un usuario al sistema.

## Registro
    POST /singup HTTP/1.1
    Host: <HOST>

    user=username&pass=password

### Parametros

* `user` : Nombre de usuario
* `pass` : Contraseña

> El campo `user` debe ser una cadena de caracteres de mayor largo que 0. Los caracteres validos matchean la siguien expresion regular: `[0-9a-z,._-]*` ademas, son case insensitive.

> El campo `pass` debe ser una cadena de caracteres de mayor largo que 6.

### Respuesta

    HTTP/1.1 201 CREATED
    {
      "success": true
    }