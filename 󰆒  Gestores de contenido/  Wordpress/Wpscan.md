
------------
- Tags: #web #wordpress #reconocimiento #herramientas
----------------------------

La herramienta **Wpscan** [^1] es comúnmente utilizada para enumerar páginas web [[WordPress]]. 

Su modo de uso es muy sencillo podríamos realizar un escaneo a modo de prueba el siguiente comando de bash:

```bash
wpscan --url http://google.com
```

Si quisiéramos enumerar usuarios válidos potenciales existentes detrás de este gestor de contenidos, podríamos ejecutar el siguiente escaneo: 

```bash
wpscan --url http://google.com --enumerate u
```

Otras de las utilidades de esta herramienta es que es capaz de aplicar fuerza bruta para descubrir credenciales validas en los paneles de autenticación.

```bash
wpscan --url http://google.com -U martín -P /usr/share/wordlists/rockyou.txt
```

Cabe destacar que este procedimiento, tambien puede aplicarse de forma manual[^2] abusando del archivo **xmlrpc.php**, siendo necesario crear para ello un script en bash o en python por ejemplo

---------------

## Referencia

[^1]: Repositorio a la herramienta en [Github](https://github.com/wpscanteam/wpscan)
[^2]: Procedimiento manual abusando del xmlrcp [[XMLRPC]] 

