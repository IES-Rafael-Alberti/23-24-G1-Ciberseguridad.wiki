El primer paso que hemos hecho fue instalar una maquina virtual con Linux Server de Base, desde 0. Tras eso, lo primero que tenemos que hacer para empezar a proteger nuestro Kernel es un:

* sudo apt-get update

Para saber si tenemos todos los paquetes instalados ya actualizados desde el principio.

Vamos a empezar con los servicios, para mostrar todos los servicios que están en ejecución sería con este comando:

* sudo systemctl list-unit-files --type service --all

Con esto podemos ver todos los procesos que están activos, pero claro nos interesa quitar algunos como por ejemplo:

* cups-browsed.service -> Su función principal es descubrir y conectar automáticamente impresoras compartidas en una red local y hacerlas disponibles para los usuarios locales del sistema
* cups.service -> Su función es proporcionar la infraestructura necesaria para administrar y manejas las impresoras y trabajos de impresión en el SO
* ModemManager.service -> Administrar y controlar los módems conectados al sistema.
* openvpn.service -> Servicio del cliente OpenVPN
* redsocks.service -> Servicio del proxy transparente redsocks

En mi máquina virtual que esta recién actualizada solo esta ModemManager.service, asi que vamos a proceder a quitar el proceso, lo que tenemos que hacer es:

* sudo systemctl stop ModemManager.service -> Paramos el servicio
* sudo systemctl disable ModemManager.service -> El servicio no se vuelve a levantar en el sistema

Si queremos volver a listar los servicios que hemos deshabilitado sería con: 

* systemctl list-unit-files --type service --all

Ahora vamos a cambiar permisos de ficheros y modificaciones de archivos, por ejemplo, ahora vamos a bloquear el acceso al resto de usuarios de la maquina a todos los ficheros que se creen en el futuro en las cuentas de usuario, que podría funcionar con estos dos comandos:

* tail -n 1 /etc/bashrc
* tail -n 1 /etc/profile
