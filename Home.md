## Links de interes
* [Applet firmador Java mas Pro](https://github.com/universitatjaumei/cryptoapplet)
* [Recibo digital: normativa](http://www.trabajo.gob.ar/recibodigital)


## Ver que tiene el token usb

Usando la API de Windows:
```
cd C:\Program Files\Java\jre7\bin
keytool -list -v -storetype Windows-MY
```

Usando PKCS11, primero crear un archivo `pkcs11.cfg`
```
name=ASECard
library=c:/windows/system32/asepkcs.dll
```
luego ejecutar
```
keytool -list -v -storetype PKCS11 -providerClass sun.security.pkcs11.SunPKCS11 -providerArg pkcs11.cfg
```