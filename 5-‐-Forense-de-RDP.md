# Forense de RDP

## Eventos en el visor de eventos de Windows

En el visor de eventos de Windows > Seguridad hay dos eventos relevantes en el uso de RDP;

### EVENT 4624: An account was successfully logged on

Se registra este evento cuando un usuario inicia sesión con éxito en un sistema. Con este ID se registran muchos inicios de sesión de distinto tipo, que se diferencian por el dato LOGON TYPE que se incluye en el mismo evento.

Los tipos de inicios de sesión son los siguientes;

![image](https://github.com/tusaa/Seguridad_RDP/assets/22240525/b3ab6733-d09d-4e9e-9561-9fedd2a597c7)
Imagen: Valores posibles de LOGON TYPE para los eventos 4624. Fuente; https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4624

Como se puede deducir de la tabla anterior, **los inicios de sesión a través de escritorio remoto** tienen de valor _Logon Type=10_

![image](https://github.com/tusaa/Seguridad_RDP/assets/22240525/9f48b543-db46-423a-a049-9da9e085c867)
Imagen; Ejemplo de un evento 4624 de inicio de sesión de escritorio remoto. Fuente; https://www.sans.org/blog/protecting-privileged-domain-accounts-restricted-admin-and-protected-users/ 

Más información; https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/event.aspx?eventid=4624 
https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624

## EVENT 4625: An account failed to log on (indicador de ataques de fuerza bruta)

Similar al anterior, se registra este evento


## Otros eventos

Los eventos más conocidos son el 4624 y el 4625, pero no siempre podremos disponer de ellos. Por ejemplo, si en un servidor la política de auditoría aplicada no registra estos eventos, o si el atacante ha tenido la precaución de borrarlos para dificultad la tarea forense. En estos casos conviene conocer que hay más eventos que pueden dar información sobre la actividad RDP. Se explican aquí; https://frsecure.com/blog/rdp-connection-event-logs/

