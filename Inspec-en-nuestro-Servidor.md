![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/2aace8d4-fb1e-43d0-b126-c8e4c78b00b3)

Por ahora tenemos este distribución, de router y de máquinas en nuestra empresa. Tenemos nuestro ordneador principal que será el Admin, donde nos pondremos a instalar en esa maquina el inspec.

Primero para instalarlo necesitamos los programas anteriores, como es el caso:

* apt-get -y install ruby ruby-dev gcc g++ make

Con estos programas, tendremos los programas base que harán falta para instalarlo, entonces, tenemos que hacer el siguiente comando:

* curl https://omnitruck.chef.io/install.sh | bash -s -- -P inspec

Con esto, tendremos el inspec instalado en nuestro dispositivo.

Tras eso, tenemos que instalar SSH en todas las maquinas para comprobar los scripts de control que vamos a hacer a cada una de las maquinas.

Y ahora, lo que debemos hacer es scripts, de los programas que queremos que tenga instalado:

* SSH:

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/ca6a3a41-cfe9-4ebc-b93c-8144f2909902)

* FTP:

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/e1e97055-b052-4cd8-9ac9-f91862c1405f)

* HTTP:

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/9f09409b-8376-42c5-a527-6f377beab3b7)

* MySQL:

![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/34cf2ee3-c677-40b3-9d02-092546a82d39)

Tras, tener todos los scripts en nuestro ordenador principal, entonces vamos a comprobar que tenemos los servicios en cada uno con los siguientes comandos, y antes de empezar tenemos que crear en todos los ordenadores menos el principal un usuario, para entrar a la maquina con ssh:


*  adduser user
*  inspec exec /root/my_nginx/controls/ssh.rb -t ssh://user:user@192.168.1.222

Cambiando la ip, dependiendo del ordenador que se haga.
