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
