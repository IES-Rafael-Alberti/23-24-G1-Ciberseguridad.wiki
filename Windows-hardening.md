# Windows

El objetivo es identificar, listar y eliminar los programas, servicios y protocolos innecesarios para un Windows 10 el que solo se usará para la navegación básica y ofimática. 
Vamos a partir de un Windows 10 profesional, instalado desde cero.

## Programas

En este apartados vamos a indicar cuales son los programas a desinstalar para tener solo lo imprescindible en nuestro sistema. 
Nos dirigimos a "Agregar o quitar programas", en esa ventana, nos aparecerá una lista con todos los programas instalados en nuestro equipo. 

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/e65c0486-cc8a-40c9-aa32-36439867e798)

Ahora vamos a empezar a desinstalar los programas prescindibles, para ello, simplemente seleccionamos el programa a desinstalar y pulsamos el botón "Desinstalar" y empezará la desinstalación del mismo.

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/c4945aec-7ee9-410f-98ce-f4e4b5bfb801)

Este paso lo vamos a repetir con todos los programas que no vamos a necesitar, a continuación, le dejaremos un lista de los programas desinstalados:

* Centro de opiniones de Windows
* El tiempo
* Grabadora de voz
* Groove Música
* Microsoft Solitaire Colection
* OneNote
* Paint 3D
* Peliculas y TV
* Portal de realidad mixta
* Recomendaciones
* Skype
* Sticky Notes
* Visor 3D
* Xbox
* Xbox Live

## Servicios

El siguiente pasito será deshabilitar o colocar en manual los servicios, con ello haremos un arranque más limpio de nuestro equipo, para ello, cliclamos en el menú inicio y escribimos "Servicios". En esta ventana nos saldrá un lista de todos los servicios de nuestro Windows, en ella los servicios pueden tener diferentes estados:

* Automático: Iniciar automáticamente cuando se inicia Windows
* Automático (inicio retrasado):Iniciar automáticamente cuando un usuario inicia sesión
* Manual: Se inicia manualmente cuando se necesita la funcionalidad que proporciona.
* Deshabilitado: Deshabilitado de forma predeterminada

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/230277b1-ff26-4bf6-9c6a-e54b01801861)

Para cambiar el estado de los diversos servicios, debemos dar clic derecho al indicado y seleccionar "propiedades", dentro de esta ventana, indicamos el tipo de inicio que queremos otorgar a ese servicio.

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/d433217e-00ea-42dc-8860-bc1d3e1dd419)

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/5c3db275-94c5-4343-a184-e717179d309b)

Esto lo realizaremos con cada servicio que queremos cambiar el tipo de inicio, a continuación, vamos a mostrar una lista de los servicios cambiados y el tipo de inicio seleccionado.

* Administración de autenticación de Xbox Live -> Deshabilitado
* Administrador de conexiones de acceso remoto ->  Manual
* Administrador de conexiones de Windows -> Manual
* Administrador de mapas descargados -> Manual
* Administrador de pagos NFC/SE -> Deshabilitado
* Aplicación Auxiliar IP -> Deshabilitado
* Cola de impresión -> Manual
* Compilador de extremo de audio de Windows -> Manual
* Control parental -> Deshabilitado
* Detección de hardware Shell -> Manual
* Directiva de extracción de tarjetas inteligentes -> Deshabilitar
* Energía -> Deshabilitado
* Estación de trabajo -> Manual
* Experiencia de usuario y telemetría asociadas -> Deshabilitado
* Fax -> Deshabilitado
* Servicios de enrutamiento de mensajes de inserción WAP -> Deshabilitado
* Servicio de panel de escritura a mano y teclado táctil -> Deshabilitado
* Servicio de red de Xbox Live -> Deshabilitado
* Servicio de usuario de difusión y GameDVR_fa29e -> Manual
* Temas -> Manual
* Ubicador de llamada a procedimiento remoto (RPC) -> Deshabilitado
* Xbox Accesories Management Sercvice -> Deshabilitado
* Partida guardada de Xbox Live -> Deshabilitar
* Registro de eventos de Windows -> Manual
* Servicio de intercambio de datos de Hyper-V -> Deshabilitado
* Servicio de latido de hyperV -> Deshabilitado
* Servicio de sincronización de hora de Hyper-V -> Deshabilitado
* Servicio de virtualización de Escritorio remoto de Hyper-V -> Deshabilitado

## Protocolos

En este apartados vamos a deshabilitar los protocolos que no son necesarios para el objetivo de uso de este equipo.

* OpenSSH Server: Este servicio lo desactivaremos igual que los servicios del apartado anterior.

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/cf514e7e-82fb-4088-95fa-aeb40c973dca)

* FTP: Para este servicios deberemos acceder a las características de Windows, para ello, hacemos clic en el menú inicio y escribimos "Agregar o desactivar características de Windows", acto seguido buscamos el servicio y desmarcamos la casilla.

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/e978d787-e671-4c64-970e-c8e9ee793877)

* IPv6: Este protocolo deberemos desactivarlos desde la configuración de red del equipo, nos dirigimos a Panel de control -> Redes e Internet -> Centro de redes y recursos compartidos, clicamos en las propiedades de nuestro adaptador de red y desmarcamos la casilla de "Protocolo de Internet versión 6".

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/11c409c8-5886-440e-99b2-c0da033e35d6)

* ICMP: Para deshabilitar este servicios nos dirigimos a la configuración avanzada de nuestro Firewall de Windows y buscamos las casillas sobre ICMP.

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/716afd5b-dd4d-4f6b-a2d9-ff333f85d5af)

* RPD: Desde el panel de control – Sistema y Seguridad – Escritorio remoto, deshabilitamos esta opción.
 
![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/9f7ea972-8580-4343-8b03-64a9ddc15a12)
 
* NFS: Este lo desactivaremos al igual que el protocolo FTP, desde caracteristicas de Windows.

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/32774777-0c94-43be-956c-15807a3fb56b)


* Telnet: Igual que el punto anterior.

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/cdae3680-fb55-4dc5-9346-65166ee1729b)

* SMB: Vamos a comprobar el estado actual del protocolo SMB, para ello en la powershell de Windows ingresamos el siguiente comando:
> Get-SmbServerConfiguration | Select EnableSMB2Protocol

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/5cf83842-8b8b-4d33-859b-980b12bb955d)

Como para nuestro ordenador no necesitamos este servicio, vamos a desactivarlo, para ello colocamos el siguiente comando para desactivar el SMB1 y SMB2 respectivamente.
> Set-SmbServerConfiguration -EnableSMB1Protocol $false  
> Set-SmbServerConfiguration -EnableSMB2Protocol $false


![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/4f8c19fb-fd72-4409-a9c0-5dcd7ae59bb3)
![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/146707444/b29526e9-d49f-4b40-aeda-b0ff80c9980d)


