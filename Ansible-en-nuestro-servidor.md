# Ansible

## Instalación del Ansible

Para poder instalar el Ansible, es necesario hacer una serie de comandos para poder garantizar su funcionamiento:

sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible

Con el primer comando, actualiza todos los paquetes del sistema para garantizar un funcionamiento adecuado. El resto de comandos, sirven para instalar todo lo necesario para que pueda funcionar el programa Ansible sin ningún tipo de problema.

Aparte, es necesario generar un fichero llamado ansible.cfg, con todas las opciones comentadas para facilitar las futuras modificaciones a este fichero.

$ ansible-config init --disabled > ansible.cfg

## Configuración Ansible

Se necesitará modificar varios archivos en si, para garantizar el funcionamiento adecuado:

### Archivo de hosts

En este inventario se pasa a colocar los clientes a los que Ansible va a conectarse. 

### Configurar las claves SSH

Para que Ansible pueda conectarse adecuadamente a los clientes, es necesario configrar las claves SSH entre el servidor Ansible y los hosts del archivo de hosts. Sin embargo, esto es sólo si los clientes de Ansible no tienen una clave pública configurada, y tienen root con contraseña habilitada.

### Comprobación de conexión

Una vez establecido todos los pasos, se establece un intento de conexión con un ping al cliente.

