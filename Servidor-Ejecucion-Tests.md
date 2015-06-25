# Test unitarios
Son tests unitarios en c++ hechos con la herramienta [Catch](https://github.com/philsquared/Catch). Se encuentran bajo la carpeta `server/test/`.

## Compilación de test
```
$ mkdir server/test_build
$ cd server/test_build
$ cmake ../test
$ make
```

## Ejecución de test
Para ejecutar todas las pruebas:
```
$ make test
```

Para tener un informe detallado acerca cada test:
```
$ cat Testing/Temporary/LastTest.log 
Start testing: Apr 28 16:19 ART
----------------------------------------------------------
1/1 Testing: NotFoundNode
1/1 Test: NotFoundNode
Command: "/home/cisco/repos/7552-taller-prog-2-2015-C1/test_build/not_found_node" "--force-colour"
Directory: /home/cisco/repos/7552-taller-prog-2-2015-C1/test_build
"NotFoundNode" start time: Apr 28 16:19 ART
Output:
----------------------------------------------------------
===============================================================================
All tests passed (5 assertions in 1 test case)

<end of output>
Test time =   0.00 sec
----------------------------------------------------------
Test Passed.
"NotFoundNode" end time: Apr 28 16:19 ART
"NotFoundNode" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Apr 28 16:19 ART

```

Además, se puede correr los tests individualmente:
```
$ ./not_found_node 
===============================================================================
All tests passed (5 assertions in 1 test case)

```

# Test de la API Rest
Son tests de integraci&oacute;n que prueban al servidor corriendo haciendole requests HTTP. Estos se encuentran en la carpeta `server/test_rest`. Para correrlos es necesario instalar las dependecias opcionales:
* [NodeJs](nodejs.org)
* [Mocha](http://mochajs.org/): `npm install -g mocha`

## Ejecucion
Se debe tener el servidor compilado para poder correr estos tests.
```
$ mkdir server/build
$ cd server/build
$ cmake -DCHECK_COVERAGE=ON ../
$ make
$ cd ../test_rest
$ npm install
$ ./run.sh
```
