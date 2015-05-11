Para la persistencia de la base de datos se usa **RocksDb**, basicamente lo que tenes es una hash table. Relacionas un indice binario con un valor tambien binario. Dentro de esta tabla, se puede tener muchas `Column Families`, esto basicamente es una agrupacion de los pares indice valor. Es util, para dar una separacion logica a los datos. La analogia en base de datos relacionales seria que cada `Column Family` seria una tabla, y las tablas solo tienen dos columnas: `clave` y `valor`, con tipo de dato binario.

Las operaciones permitidas son:
* `Get`: Obtiene el valor binario binario o devuelve error si el indice no existe.
* `Seek`: (sobre iterador) busca el indice que comience con el argumento
* `Next/Prev`: (sobre iterador) mueve el iterador para delante o para atras (el orden es el definido por el `Comparator`)
* `Put`: Agrega/modifica un valor
* `Merge`: Hace un merge de un valor, hay que definir un `MergeOperator` para la `Column Family`, util para cuando hay que modificar parte de un valor guardado, asi no se hace el `Get` y dsp el `Put`.
* `Delete`: Borra el par clave valor.

***Nota:*** Rocksdb es threadsafe, no hay problema de compartir instancia de la `db` y/o los `Column Families` en distintos threads!.

Basicamente se usa un singleton para cada entidad de la db que guarda la instancia de la base de datos y de su column family.

## DbManager
Para la creacion y manejo de las instancias de la db y los column families se usa una clase llamada `DbManager`. Esta instancia las clases correspondiente configurando sus `comparators` y `merge operators`. Y setea los singletons de todas las entidades de la base de datos.

## Mensajes

Utiliza `DbComparator` y una `Column Family` propia.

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