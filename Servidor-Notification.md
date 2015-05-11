## Notificaciones

Utiliza `DbComparator` y una `Column Family` propia.

#### Clase ####

La clase que abstrae el uso de las notificaciones es: `Notification`. Definida en el archivo `src/db/notification.h`

#### Formato de indice ####

    <nombre de usuario>/<id de la notificacion>

Donde:
* `<nombre de usuario>`: es el nombre de usuario
* `/`: es el caracter `/`
* `<id de la notificacion>`: es el tiempo en microsegundos ( `uint64_t` ) puesto en big endian.

Se utilizo este tipo de indice para que al utilizar `DbComparator` queden las notificaciones de un usuario todas juntas (no mezclados con los de otros), entonces es mas facil poder iterar a traves de ellas.

#### Formato del contenido ####

    [NotificationType][data]

Donde:
* `[NotificationType]`: valor del enum, representa el tipo de notificacion
* `[data]`: los datos (en string) que guarda la notificacion

La fecha de la notificacion la guarda el indice, por eso no esta en el contenido.