![Aspose Words afaa905a-700d-4fe0-abf6-2addd0f3948f 001](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/06af3b6f-9c7e-4337-9847-a327f047c103)

Pasos para WireGuard Configuración router:

1. Conectar un Ubuntu desktop a la red
1. Entrar al navegador y poner ip del router para acceder a su configuración: 192.168.1.1
1. Cambiar la ip del interfaz para poner la ip en la red (puerta de enlace, pero no en gateway)-> Pulsar en Network/Interfaces y modificar LAN pulsando el botón Edit.

![Aspose Words afaa905a-700d-4fe0-abf6-2addd0f3948f 002](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/cb41b601-253f-48d7-a82d-41aeb8969c97)

![Aspose Words afaa905a-700d-4fe0-abf6-2addd0f3948f 003](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/a7c1ba99-b1ae-4984-bc47-d5e070fda6ac)

4. Cambiar la IP puesta, por la IP que se requiera. Luego tocará esperar 90 segundos.
4. Reiniciar los dispositivos (tanto el Ubuntu Desktop, como los equipos que cojan IP del DHCP) para la asignación de las nuevas ips.
4. Entrar en el Router con la IP establecida.
4. Dentro del Router, ir a Routing/add/interface. Con interfaz lan, Routing Type unicast, Target (La IP a la que quieres acceder) y el Gateway (La IP que va a tener el WireGuard en la zona.)

![Aspose Words afaa905a-700d-4fe0-abf6-2addd0f3948f 004](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/0d27d7ad-feaa-4f1e-b1ad-10d1075f4f41)

![Aspose Words afaa905a-700d-4fe0-abf6-2addd0f3948f 005](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/34cd39d0-7026-4268-9522-03fab3e9f798)

8. Después, tenemos que pulsar en Network/Firewall/Port Fowards. Añadimos uno nuevo el cúal, sería: Añadir un nombre, Source Zone wan, puerto externo el que vamos a usar para conectarnos, en este caso 58521, Destination Zone Ian, Ip Address donde vamos a tener el servidor de Wireward e Internal Port con el que vamos a conectar del otro servidor, en este caso 58721

![Aspose Words afaa905a-700d-4fe0-abf6-2addd0f3948f 006](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/b5ccf57e-084a-4cf6-a53d-ad2c57a5e1db)

![Aspose Words afaa905a-700d-4fe0-abf6-2addd0f3948f 007](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/80dcbcf4-d4e0-44b2-935b-920b4772f7b8)

9. Tras terminar de configurar, ahora tenemos que hacer sudo apt update en el ordenador donde vamos a instalar el wireguard. Tras eso instalamos wireguard: sudo apt get install wireguard
9. En los dos ordenadores, donde vamos a instalar wireguard, tenemos que crear la clave pública y privada, para crearlo:
- wg genkey> host-1.key -> Crea clave privada y lo pone en el archivo
  1. wg pubkey < host-1.key > host-1.pub -> Coge la clave pública y lo `pone el archivo .pub
11. Tras eso tenemos que crear un archivo de configuración llamado wg0.conf dentro del directorio /etc/wireguard:
    1. nano /etc/wireguard/wg0.conf
12. Y ya dentro de ese archivo tenemos que escribir lo siguiente:

[Interface]

PrivateKey = \*Copiar clave privada generada (host-1.key)\*

Address = 10.0.0.1/32 (tunel ficticio de conexión)

ListenPort = 58721 (puerto de la interfaz de wireguard)

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens3 -j MASQUERADE

PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens3 -j MASQUERADE SaveConfig = true

SaveConfig = true

Cambiar el interfaz de red en los puntos “PostUp y PostDown”

[Peer]

PublicKey = \*public key generada en el servidor de destino\*

Endpoint = \*IP de la nube sin la máscara de red con el puerto\*

AllowedIPs = 192.168.3.0/24(Red de donde haces la configuracion), IP del otro tunel

![Aspose Words afaa905a-700d-4fe0-abf6-2addd0f3948f 008](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/007d3300-accc-430f-9725-561e0adf9cbd)


\---------------------------------------------------------------------------------------------------------

13. Tras eso tenemos que levantar el archivo de configuración y se hace con el siguiente comando:
- wg-quick up /etc/wireguard/wg0.conf (si falla instala iproute2 y iptables)
14. wg show se muestra la interfaz. Si recibe y envía, Enhorabuena, funciona. Se puede hacer ping a las IP del otro lado del circuito para comprobar si funciona.

![Aspose Words afaa905a-700d-4fe0-abf6-2addd0f3948f 009](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/e88411c8-d598-44da-858a-6304b3ecb279)


