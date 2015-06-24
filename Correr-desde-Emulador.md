## Correr

```
$ android update project -p . --target android-17 --subprojects
$ ant debug
$ adb devices
$ adb install ./bin/LoginActivity-debug.apk
$ adb shell am start -n whatsapp.client/whatsapp.client.LoginActivity
```

## Desinstalar
```
$ adb uninstall whatsapp.client
```

## Log de android
```
$ adb logcat
```

## Usando un device fisico
Si se conecta un device por usb, se le activa el modo desarrollador y el modo debug por usb. Se pueden usar los comandos anteriores agregandole el flag `-d`.