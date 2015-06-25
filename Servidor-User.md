Es la `ColumnFamily` utilizadas por las entidades:
* `User`
* `Avatar`
* `Profile`
* `Checkin`
* `SuscriberList`

Utiliza el db comparator `DbComparator` y el merge operator `UserMergeOperator`.

## User
Entidad que guarda la contra&nacute;a de cada usuario. Para una mayor seguridad no se guarda la misma en texto plano, si no, que se guarda un hash de la misma. Actualmente se esta utilizando md5.

### Formato de &iacute;ndice
```
[username]
```

Donde:
* `[username]` es el nombre de usuario.

## Avatar
Entidad que guarda el avatar de un usuario.

### Formato de &iacute;ndice
```
[username]/avatar
```
Donde:
* `username` es el nombre de usuario.

## Profile
Entidad que guarda toda la informaci&oacute;n relacionada con el perfil de un usuario. Es decir, guarda apodo, estado, &uacute;ltima conexi&oacute;n, etc.

### Formato de &iacute;ndice
```
[username]/profile
```
Donde:
* `username` es el nombre de usuario.

## Checkin
Entidad que guarda la informaci&oacute;n del checkin de un usuario.

### Formato de &iacute;ndice
```
[username]/checkin
```
Donde:
* `username` es el nombre de usuario.

## SuscriberList
Entidad que guarda todos los usuarios que estan suscriptos a las actualizaciones de dicho usuario. Es decir, todos los que tiene a dicho usuario en su lista de contactos. Estas actualizaciones son cambios de perfil, checkin, etc.

### Formato de &iacute;ndice
```
[username]/suscriber
```
Donde:
* `username` es el nombre de usuario.
