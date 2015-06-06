En la carpeta `server` esta el script `generate_ssl_certificates.sh`. Este se utiliza para generar las llaves rsa para utilizar el protocolo `SSL`. A dicho script se le debe especificar el nombre de dominio que tendra el servidor.

    generate_ssl_certificates.sh <domain_name>

Se generaran 3 archivos
* `<domain_name>_server.pem` : Archivo a especificarle al servidor mediante el flag `-s` o `--ssl`
* `<domain_name>_client.pem` : 
* `<domain_name>_ca.pem` : Archivo a distribuir, los clientes que hagan el request deben tenerlo para validar el certificado del servidor.

## Utilizando mediante curl
La herramienta de consola `curl` permite especificarle el archivo de claves `ca` para poder validar l certificado del servidor. Esto se hace mediante el flag `--cacert`

    curl --data "user=nico&pass=123456" "https://<domain_name>:8000/signup" --cacert <domain_name>_ca.pem