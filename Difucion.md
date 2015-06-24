`/broadcast`

## Escritura
Este nodo se usará para enviar un mensaje a todos los usuarios conectados.

```
POST /broadcast HTTP/1.1
Host: {HOST}

message=este+es+un+lindo+mensaje
```

### Parámetros
* `message`: [string] Mensaje a enviar
* `file`: [binary] *opcional* Archivo a enviar
* `file_type`: [string] *opcional* MIME type del archivo enviado

### Respuesta

```
HTTP/1.1 201 CREATED
{
  "messages": [
    {
       "to": [string] usuario
       "id": [string] Identificador del mensaje
  ],
  "time": [epoch] Fecha del mensaje
}
```