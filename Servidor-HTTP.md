El servidor http se implemento sobre [mongoose](github.com/cesanta/mongoose). Se desarrollo una abstracci&oacute;n en clases:
* `MgServer`: crea un servidor que despacha los request. Da la posibilidad de hacer un servidor threado.
* `MgConnection`: representa una conexi&oacute;n.

## Nodos
Para desarrollar la estructura REST de endpoints, se utiliz&oacute; in dise&ntilde;o de &acute;rbol. Toda la estructura esta compuesta por un nodo raiz, `RootNode`, que tiene hijos. Cada hijo analiza una parte de la url y decide si la url le corresponde a el o a alguno de sus hijos.

Se implementaron las clases:
* `WANode`: Clase b&aacute;sica de nodo.
* `WAStrNode`: Nodo que analiza el principio de la url y chequea si le corresponde a si mismo o a alguno de sus hijos.
* `WAParentNode`: Nodo que posee hijos.
* `WAMethodNode`: Nodo que implementa m&eacute;todos para un facil manejo de los request `POST`, `GET` y `DELETE`.

## Estructura de nodos
```
 RootNode "/"
    ├── AuthNode "auth"
    ├── BroadcastNode "broadcast"
    ├── ContactsNode "contacts"
    ├── UserNode "user/"
    │   ├── AvatarNode "avatar"
    │   ├── CheckinNode "checkin"
    │   ├── MessagesNode "messages"
    │   ├── ProfileNode "profile"
    │   └── NotFoundNode
    ├── NotificationNode "notification"
    ├── SignupNode "signup"
    └── NotFoundNode
```