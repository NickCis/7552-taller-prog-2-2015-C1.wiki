Es la `ColumnFamily` utilizada para guardar todos los `access_tokens` de los usuarios. Es utilizada solo por la entidad `AccessToken`.

No utiliza ningun tipo especial de `Comparator` ni `MergeOperator`.

## Formato de &iacute;ndice

```
[access_token]
```
Donde:
* `[access_token]`: es el `access_token`.

## Contenido
```
[username]
```
Donde:
* `[username]`: es el nombre de usuario de dicho `access_token`