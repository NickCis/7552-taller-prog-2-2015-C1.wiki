Nodo relacionado con la (des)autenticacíon.

## Autenticando
    POST /auth HTTP/1.1
    Host: <HOST>

    user=username&pass=password

### Parametros

* ´user´ : Nombre de usuario
* ´pass´ : Contraseña

### Retorno

    {
      "access_token": [string] token de acceso a usar en la api
    }

## Desautenticación

    DELETE /auth/{access_token} HTTP/1.1
    Host: <HOST>

### Retorno

    {
      "success": true
    }