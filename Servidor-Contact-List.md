Es la `ColumnFamily` utilizada para guardar las listas de contactos de los usuarios. Es utilizado por la entidad `ContactList`.

No utiliza ningun tipo especial de `Comparator`, pero utiliza el `MergeOperator` para listas, `ListMergeOperator`.

## Formato de &iacute;ndice

```
[username]
```
Donde:
* `[username]`: es el nombre de usuario

## Contenido
```
[length user 1][username 1]...[length user n][username n]
```
Donde:
* `[length user]`: es el largo del nombre de usuario
* `[username]`: es el nombre de usuario