<p align="center">
    <img src="https://private-user-images.githubusercontent.com/192613022/408294326-98e3db15-c1e5-4b4f-a008-8b7c243846e8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzgyNzEzNDYsIm5iZiI6MTczODI3MTA0NiwicGF0aCI6Ii8xOTI2MTMwMjIvNDA4Mjk0MzI2LTk4ZTNkYjE1LWMxZTUtNGI0Zi1hMDA4LThiN2MyNDM4NDZlOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDEzMFQyMTA0MDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lYTBiYzMyMTFhMmRjYTgzYTBmYjkxMTNiMWMyMDM5MDMzZGE1OWNiMzlhNjI0MWNlMDAxODNkN2JlN2JjNzBiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.SagYV8D1Bg6pM4h9ht-mYnzomUi3u_7Neh58LA3DShU" alt="UCUENCATEC" width="370"/>
    <img src="https://private-user-images.githubusercontent.com/192613022/408294364-b9bc4c26-9e94-436f-839a-229a55e64bfc.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzgyNzEzNDYsIm5iZiI6MTczODI3MTA0NiwicGF0aCI6Ii8xOTI2MTMwMjIvNDA4Mjk0MzY0LWI5YmM0YzI2LTllOTQtNDM2Zi04MzlhLTIyOWE1NWU2NGJmYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDEzMFQyMTA0MDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mMjA5MWU5ZDEzNDZiZTg2ZDgwN2Q0ZjgwZWQ1YjVlNzViNjJjZmFiODY0MzM0OWIzYzE4MjM3MjI5ZGJlNWIxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.UJrQHL1YSE_tj60Du42T8GXv2Y1F4JZ5Gm7l9JQkoRQ" alt="TEC.AZUAY" width="370"/>
</p>

<h1 align="center">Servidor Issabel</h1>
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






