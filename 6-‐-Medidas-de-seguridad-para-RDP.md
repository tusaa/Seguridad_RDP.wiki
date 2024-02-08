# Medidas de seguridad para proteger RDP

## La medida más importante; No exponer el servicio RDP a internet

Una de las medidas principales para proteger RDP es restringir su uso dentro de la red interna de la corporación, no exponiendo el puerto de RDP en internet (ya sea el puerto 3389 por defecto u otro si éste ha sido cambiado). La estrategia más habitual para estos casos es exigir la conexión a la VPN corporativa (preferiblemente con 2FA) para acceder desde internet a cualquier equipo a través de RDP.

En la página web https://trunc.org/learning/brute-force-attacks-against-windows-remote-desktop se comenta el experimento de exposición de un servicio RDP, que llegó a recibir, **en un sólo día más de 36.000 ataques de fuerza bruta**.

## Medidas específicas contra los ataques de diccionario o de fuerza bruta

* Política de contraseñas robusta (con claves > 16 caracteres)
* Uso de 2FA (segundo factor) para completar el proceso de autenticación.
* Bloqueo de cuentas, al detectarse cierta cantidad de logins fallidos en una determinada cantidad de tiempo.

![5](https://github.com/tusaa/Seguridad_RDP/assets/22240525/5294e06c-968f-4236-9ef4-1689df2db6ca)
Imagen; políticas de bloqueo de cuentas. Fuente; https://www.hackingarticles.in/remote-desktop-penetration-testing-port-3389/ 

## Medidas específicas contra los ataques _Man-in-the-middle_

* Usar _Network Level Authentication_ (NLA)

## Medidas contra las vulnerabilidades de RDP (Bluekeep)

* Mantener los sistemas permanentemente actualizados
* Deshabilitar RDP o cerrar el puerto 3389 si no se hace uso del servicio.

## Medidas contra el volcado de credenciales y el robo de sesiones RDP

* Reinicio periódico de los servidores para evitar el cacheo de credenciales RDP más tiempo del necesario.

* Esta medida consiste en liberar sesiones RDP cuando han dejado de usarse o tienen un tiempo de inactividad.

![19](https://github.com/tusaa/Seguridad_RDP/assets/22240525/1166ec2a-f2e9-4bd5-a93b-309c7b0ffecd)
Imagen; configuración de GPO para finalizar sesiones inactivas. Fuente; https://www.hackingarticles.in/remote-desktop-penetration-testing-port-3389/



## "Medidas" por oscuridad

Este tipo de medidas no aumenta el nivel de protección de un sistema, sólo lo ubica en un lugar inesperado para hacer más difícil su descubrimiento. **No deben considerarse medidas de seguridad** por sí solas. El efecto que se consigue con estas medidas es una reducción en el número de ataques recibidos. También son útiles para reducir el ruido en los logs.

* Cambio del puerto por defecto 3389 para RDP.

* Deshabilitar las cuentas por defecto con nombre "Administrator", "Administrador", "admin" y utilizar en su lugar otras cuentas de usuario. (Véase la sección [Estadísticas de ataques a RDP](4-‐-Ataques-a-RDP) )



