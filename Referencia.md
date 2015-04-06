Esta es una lista de los nodos raiz. A traves de estos nodos se puede acceder a toda la información de la plataforma.

## Nodos

* `/auth` : [[Autenticación|Autenticación]]
* `/conversation` : [[Conversaciones|Conversaciones]]
* `/user` : [[Usuarios|Usuarios]]
* `/notification` : [[Notificaciones|Notificaciones]]

## Escritura en nodos

La escritura a los nodos mediante `POST` se podrá hacer usando tanto `application/x-www-form-urlencoded` como `multipart/form-data`. Se recomienda solo usar `multipart/form-data` cuando se envie data binaria como por ejemplo imágenes. Preferir la otra disposición de contenido.
