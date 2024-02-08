# Enumeración de RDP

## Hacking con Buscadores

Gracias a buscadores _Google, Bing, o Shodan_ es posible encontrar servidores RDP que podrían ser vulnerables. Para ello nos aprovechamos de una funcionalidad de la herramienta nativa de escritorio remoto de Windows. Con el cliente nativo, es posible crear ficheros .RDP que guarden la configuración de una conexión de escritorio remoto. Estos ficheros son archivos de texto que pueden guardar información de interés para un atacante; direcciones IP, puertos, usuarios y contraseñas. En algunos casos también la versión del sistema operativo y las aplicaciones publicadas por RDP.

En la búsqueda con Google utilizaremos el parámetro _ext_ para indicar que buscamos ficheros con extensión .RDP y incluiremos algunas de las palabras que aparecen en el contenido de los ficheros .rdp, como por ejemplo "full address" (para indicar la dirección del servidor) "username" o "password"

![image](https://github.com/tusaa/Seguridad_RDP/assets/22240525/5891da6c-b07f-4d1a-bae5-f71e942c04b4)

![image](https://github.com/tusaa/Seguridad_RDP/assets/22240525/ec1235aa-9e9e-484a-927b-7a6f40f8a3a8)


Bibliografía;   García García, C., Martín, V., & González, P. (2021). Hacking Windows : ataques a sistemas y redes Microsoft (2a ed. ampl. y act.). 0xWord.

## Enumeración con nmap

Búsqueda de servidores con el servicio RDP a la escucha (en el puerto por defecto 3389);

```
nmap -A -Pn -p 3389 192.168.0.0/24
```
Explicación de estos parámetros de nmap:
 * -A = detección de sistema operativo y versión. 
 * -Pn = No comprobar si el equipo está vivo mediante ping
 * -p 3389  = consultar el puerto 3389

