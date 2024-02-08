# Medidas de seguridad para proteger RDP

## Contra los ataques de diccionario o de fuerza bruta

* Política de contraseñas robusta (con claves > 16 caracteres)
* Uso de 2FA (segundo factor) para completar el proceso de autenticación.
* Bloqueo de cuentas, al detectarse cierta cantidad de logins fallidos en una determinada cantidad de tiempo.

## "Medidas" por oscuridad

Este tipo de medidas no aumenta el nivel de protección de un sistema, sólo lo ubica en un lugar inesperado para hacer más difícil su descubrimiento. **No deben considerarse medidas de seguridad** por sí solas. El efecto que se consigue con estas medidas es una reducción en el número de ataques recibidos. También son útiles para reducir el ruido en los logs.

* Cambio del puerto por defecto 3389 para RDP.

* Deshabilitar las cuentas por defecto con nombre "Administrator", "Administrador", "admin" y utilizar en su lugar otras cuentas de usuario.

Según https://trunc.org/learning/brute-force-attacks-against-windows-remote-desktop el 75% de los ataques a RDP se efectuaron contra el usuario "Administrator" o "Administrador"

![image](https://github.com/tusaa/Seguridad_RDP/assets/22240525/1f2900b5-bf9d-4f2e-8aad-ae77b81495ad)
Imagen; Usuarios más utilizados en los ataques de fuerza bruta mediante RDP a los servidores de TRUNC. Fuente; https://trunc.org/learning/brute-force-attacks-against-windows-remote-desktop 

## No exponer el servicio RDP a internet

Una de las medidas principales para proteger RDP es restringir su uso dentro de la red interna de la corporación, no exponiendo el puerto de RDP en internet (ya sea el puerto 3389 por defecto u otro si éste ha sido cambiado). La estrategia más habitual para estos casos es exigir la conexión a la VPN corporativa (preferiblemente con 2FA) para acceder a cualquier equipo a través de RDP.

En la página web https://trunc.org/learning/brute-force-attacks-against-windows-remote-desktop se comenta el experimento de exposición de un servicio RDP, que llegó a recibir, **en un sólo día más de 36.000 ataques de fuerza bruta**.
