![image](https://github.com/IES-Rafael-Alberti/23-24-G1-Ciberseguridad/assets/91952085/2aace8d4-fb1e-43d0-b126-c8e4c78b00b3)

Por ahora tenemos este distribución, de router y de máquinas en nuestra empresa. Tenemos nuestro ordneador principal que será el Admin, donde nos pondremos a instalar en esa maquina el inspec.

Primero para instalarlo necesitamos los programas anteriores, como es el caso:

* apt-get -y install ruby ruby-dev gcc g++ make

Con estos programas, tendremos los programas base que harán falta para instalarlo, entonces, tenemos que hacer el siguiente comando:

* curl https://omnitruck.chef.io/install.sh | bash -s -- -P inspec

Con esto, tendremos el inspec instalado en nuestro dispositivo.