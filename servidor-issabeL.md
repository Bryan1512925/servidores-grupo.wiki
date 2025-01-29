Instalación y configuración del servidor Issabel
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

sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
sudo firewall-cmd --zone=public --add-port=443/tcp --permanent
sudo firewall-cmd --zone=public --add-port=22/tcp --permanent
sudo firewall-cmd --zone=public --add-port=5060-5065/udp --permanent
sudo systemctl start firewalld
sudo systemctl enable firewalld
sudo firewall-cmd --reload

sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
sudo firewall-cmd --zone=public --add-port=443/tcp --permanent
sudo firewall-cmd --zone=public --add-port=22/tcp --permanent
sudo firewall-cmd --zone=public --add-port=5060-5065/udp --permanent
sudo firewall-cmd --zone=public --add-port=10000-20000/udp --permanent








