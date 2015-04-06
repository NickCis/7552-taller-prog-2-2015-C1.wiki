Desde este nodo y sus subnodos se realizaran todas las acciones relacionadas con los usuarios, ya sea, pedido de estado, envio de mensajes.

* `/user/{user-name}`: Representa a un usuario.
* `/user/me`: Representa al usuario conectado, es un alias, a `/user/{user-name}` utilizando el `{user-name}` del usuario actual.

''Nota:'' Todas las llamadas requieren de su `access_token` correspondiente!.

Existen los siguientes subnodos:
* `/user/{user-name}/profile`: [[Perfil|Usuarios-Perfil]]
* `/user/{user-name}/avatar`: [[Avatar|Usuarios-Avatar]]
* `/user/{user-name}/checkin`: [[Checkin|Usuarios-Checkin]]
* `/user/{user-name}/messages`: [[Mensajes|Usuarios-Mensajes]]