

## Mensajes

Utiliza `DbReverseComparator` y una `Column Family` propia.

Ademas el valor cuyo indice es `<nombre de usuario menor>/<nombre de usuario mayor>/` guarda el id del ultimo mensaje.

#### Clase ####

La clase que abstrae el uso de los mensajes es: `Message`. Definida en el archivo `src/db/message.h`

#### Formato de indice ####

    <nombre de usuario menor>/<nombre de usuario mayor>/<id del mensaje>

Donde:
* `<nombre de usuario menor>`: es el nombre de usuario (en minusculas) que es menor comparandolo con el otro lexicamente
* `/`: es el caracter `/`
* `<nombre de usuario mayor>`: es el nombre de usuario (en minusculas) que es mayor comparandolo con el otro lexicamente
* `<id del mensaje>`: es el tiempo en microsegundos ( `uint64_t` ) puesto en big endian.

Se utilizo este tipo de indice para que al utilizar `DbComparator` queden los mensajes de una misma conversacion todos juntos (no mezclados con los de otras conversaciones), entonces es mas facil poder iterar a traves de ellos.

#### Formato del contenido ####

    [MessageHeader][from length][from][msg length][msg]

Donde:
* `[MessageHeader]`: es la estructura `Message::MessageHeader`
* `[from length]`: es el largo del emisor
* `[from]`: es emisor
* `[msg length]`: largo de msg
* `[msg]`: mensaje

La fecha del mensaje la guarda el indice, por eso no esta en el contenido.

`[MessageHeader]` guarda informacion acerca de cuando el usuario recibio el mensaje, cuando lo leyo y si el mensaje tiene un archivo asociado.