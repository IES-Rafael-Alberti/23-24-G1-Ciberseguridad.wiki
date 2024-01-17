# Linux

El primer paso que hemos hecho fue instalar una maquina virtual con Linux Server de Base, desde 0. Tras eso, lo primero que tenemos que hacer para empezar a proteger nuestro Kernel es un:

* sudo apt-get update

# Servicios 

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

# Permisos de Ficheros

Ahora vamos a cambiar permisos de ficheros y modificaciones de archivos, por ejemplo, ahora vamos a bloquear el acceso al resto de usuarios de la maquina a todos los ficheros que se creen en el futuro en las cuentas de usuario, que podría funcionar con estos dos comandos:

* tail -n 1 /etc/bashrc
* tail -n 1 /etc/profile

Tras ello vamos a modificar el permiso de el directorio de inicio debido a que teine archivos importantes relacionados con el kernel de Linux. Para ellos tenemos que acceder a lo siguiente:

* sudo nano /etc/fstab

Tras ello agregamos en la última linea:
![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/3cb9c7a9-e63e-4c2c-af03-90f91b988a99)

Y con eso, configuramos el propietario del archivo con el siguiente comando:

* sudo chown root:root /etc/fstab

Muchas veces, en varios sistemas, es necesario deshabilitar el uso de memorias USB. Vamos a proceder a hacerlo. Para ello, vamos al siguiente fichero:

* sudo nano /etc/modprobe.d/blacklist.conf

Y ya dentro, al final del fichero ponemos lo siguiente:

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/46cd137c-e710-4e0d-b448-46f1279f7664)

Otra forma, con las que podemos proteger nuestra máquina es verificando los puertos que tenemos abiertos. Podemos hacerlo con el siguiente comando:

* netstat -antp

Otra forma que podemos proteger nuestra máquina es habilitar SELinux, que es un mecanismo de seguridad de control de acceso. Para configurarlo tenemos que:

* Acceder al siguiente fichero -> sudo nano /etc/selinux/config
* Asegurar que este asi:  -> SELINUX=enforcing

Otra cosa que podemos hacer, es establecer los permisos a disintios archivos importantes, para segurarse que un usuario sin permisos acceda:

![2](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/6f0a6722-202c-464c-a1ff-c21b5b4f48de)


