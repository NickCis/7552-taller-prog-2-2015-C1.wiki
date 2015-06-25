```
$ ./server --help
Usage: ./server [OPTION]
  -p, --port=puerto             Especificar el puerto a utilizar [default: 8000]
  -l, --log-file=file           Especificar path de archivo de log '-' para stdout [default: -]
  -L, --log-level=level         Especificar nivel de log (error, warn, info, debug) [default: debug]
  -t, --threads=num             Cantidad de threads [default: 1]
  -d, --db-path=level           Path de la base de datos [default: /tmp/test_db]
  -s, --ssl=file                Path del certificado ssl. Si es vacio no se usara [default: ]
```