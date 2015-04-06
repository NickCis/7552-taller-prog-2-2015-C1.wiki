Nodo relacionado con la (des)autenticacíon.

## Autenticando
    POST /auth HTTP/1.1

    user=username&pass=password

### Parametros

* ´user´ : Nombre de usuario
* ´pass´ : Contraseña

### Retorno

    {
      "access_token": "asdasdadasd"
    }


* ´access_token´: es el token de acceso a usar en la api
