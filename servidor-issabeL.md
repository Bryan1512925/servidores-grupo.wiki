Instalación y configuración del servidor Issabel



Link del archivo .iso:https://www.issabel.org/
***
> 1. Actualización de paquetes y del sistema mediante comandos de yum:

*> sudo yum update -y* -> Actualiza todos los paquetes instalados en el sistema

*> sudo yum install -y wget* -> Instala la herramienta de wget, importante para descargar archivos desde internet.

> - 1.1 Instalación de la iso de issabel:

- *wget -O - http://repo.issabel.org/issabel4-netinstall.iso | sudo dd of=/dev/sdX bs=4M* -> Mediante este comandose descarga la ISO de instalación de Issabel y la graba en la carpeta /dev/sdX*
***
> 2. Instalación y configuración del firewall 

Mediante los dos siguientes comandos se puede realizar respectivamente: 

- *sudo systemctl start firewalld* -> Inicia el servicio del firewall*

- *sudo systemctl enable firewalld* -> Configura el firewall para iniciar junto al sistema de forma automática al arrancarlo.*
***
> 3. Se abren los puertos necesarios para el firewall

- *El comando firewall-cmd --zone=public --add-port=XX/protocol --permanent -> Abre los puertos en la zona pública del firewall.*

-*sudo firewall-cmd --zone=public --add-port=80/tcp --permanent* -> El numero 80 indica acceso mediante web, es decir vía HTTP*

-*sudo firewall-cmd --zone=public --add-port=443/tcp --permanent -> 443 indica acceso web seguro.*

-*sudo firewall-cmd --zone=public --add-port=22/tcp --permanent -> Número 22 es el acceso SSH mediante acceso remoto.*

-*sudo firewall-cmd --zone=public --add-port=5060-5065/udp --permanent -> El número 5060-5065 indica el protocolo de SIP para el servidor de VoIP.*

- sudo firewall-cmd --reload -> Aplica los cambios realizados en el firewall. 

sudo firewall-cmd --zone=public --add-port=10000-20000/udp --permanent -> Útil para realizar el RTP, audio para el servidor de voz ip.

![serverissabel](https://github.com/user-attachments/assets/34e328f2-c3e7-43a2-8b7a-d647f18ee3c8)






