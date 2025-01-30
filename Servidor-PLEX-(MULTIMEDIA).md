<p align="right">
    <img src="https://private-user-images.githubusercontent.com/192613022/408294326-98e3db15-c1e5-4b4f-a008-8b7c243846e8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzgyNzEzNDYsIm5iZiI6MTczODI3MTA0NiwicGF0aCI6Ii8xOTI2MTMwMjIvNDA4Mjk0MzI2LTk4ZTNkYjE1LWMxZTUtNGI0Zi1hMDA4LThiN2MyNDM4NDZlOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDEzMFQyMTA0MDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lYTBiYzMyMTFhMmRjYTgzYTBmYjkxMTNiMWMyMDM5MDMzZGE1OWNiMzlhNjI0MWNlMDAxODNkN2JlN2JjNzBiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.SagYV8D1Bg6pM4h9ht-mYnzomUi3u_7Neh58LA3DShU" alt="UCUENCATEC" width="370"/>

<p align="left">
    <img src="https://private-user-images.githubusercontent.com/192613022/408294364-b9bc4c26-9e94-436f-839a-229a55e64bfc.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzgyNzEzNDYsIm5iZiI6MTczODI3MTA0NiwicGF0aCI6Ii8xOTI2MTMwMjIvNDA4Mjk0MzY0LWI5YmM0YzI2LTllOTQtNDM2Zi04MzlhLTIyOWE1NWU2NGJmYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDEzMFQyMTA0MDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mMjA5MWU5ZDEzNDZiZTg2ZDgwN2Q0ZjgwZWQ1YjVlNzViNjJjZmFiODY0MzM0OWIzYzE4MjM3MjI5ZGJlNWIxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.UJrQHL1YSE_tj60Du42T8GXv2Y1F4JZ5Gm7l9JQkoRQ" alt="TEC.AZUAY" width="370"/>
</p>

<h1 align="center">Servidor Plex</h1>
 
****Instalación del servidor plex****
* Pasos para descargar, instalar y configurar Plex Media Server

https://www.plex.tv/media-server-downloads/#plex-media-server

1. Primero se debe realizar respectivamente los comandos de:

- sudo apt update

- sudo apt upgrade 

*Este paso asegura que los archivos se encuentren actualizados a la versión más reciente para prevenir que se presenten errores durante la instalación.*
***
2. Se procede a utilizar el comando wget.

- *Si previamente no se tenía instalado el aplicativo de wget, se lo deberá descargar desde la terminal durante el proceso de la instalación*

- Una vez realizado los pasos anteriores se deberá ingresar el siguiente comando en la terminal para descargar el archivo ISO de Plex Media Server:

$ wget https://downloads.plex.tv/plex-media-server-new/1.23.4.4712-1f0ed4aea/redhat/plexmediaserver-1.23.4.4712-1f0ed4aea.x86_64.rpm

- Esta acción habrá descargado el rpm de plexmediaserver en el sistema, por lo que para poder instalarlo se deberá utilizar el comando rpm -ivh . Se debe utilizar sudo para hacerlo; caso contrario, se presentará un error de permiso denegado.

```bash
sudo rpm -ivh plexmediaserver-1.23.4.4712-1f0ed4aea.x86_64.rpm
```

Una vez que ya han sido realizados los pasos anteriores el servidor multimedia de Plex ya se encuentra instalado en el servidor.

- Se deberá habilitar el servidor para que pueda funcionar, para ello se usa el comando: 
$ sudo systemctl enable plexmediaserver.service
Puede comprobar el estado del servidor multimedia Plex emitiendo este comando.
```bash
$ systemctl status plexmediaserver.service 
```
*Como medida preliminar antes de configurarlo, se procede a crear un directorio en donde se desee almacenar el contenido de plex fuera de la carpeta de inicio. La razón para tenerlo fuera de la carpeta de inicio es debido a que, centOS solo permite de manera predeterminada que el propietario de la carpeta de inicio acceda a ella, no cualquier grupo. Por lo tanto, no se quiere cambiar los permisos de toda la carpeta de inicio. Simplemente se puede usar una carpeta fuera de la carpeta de inicio y darle acceso a plex.*

`$ sudo mkdir /plexmovies`

![SPLEX2](https://github.com/user-attachments/assets/232dff0b-f312-41bc-ad86-58a821673755)


Ahora se desea agregar el usuario plex a nuestro grupo de usuarios y cambiar la propiedad para que plex pueda leer desde la carpeta.

![SPLEX](https://github.com/user-attachments/assets/7d27b1a3-db8c-4775-944a-2e15494c9f3e)

```bash
$ sudo usermod -a -G jeff plex
Ese comando agrega plex al grupo “jeff”. El grupo será tu nombre de usuario a menos que se hayan creado grupos separados específicamente```

* Se cambia la propiedad y los permisos.
`$ sudo chown jeff:jeff /plexmovies/`
$ chmod 755 /plexmovies/
Dado que el usuario plex está en el grupo de usuario

s, no debería existir problemas para que plex encuentre el contenido.

Para asegurarse de que todos los cambios se realicen y la configuración se realice correctamente, se debe reinciar plexmediaserver.service con el comando

> $ sudo systemctl restart plexmediaserver.service

Configuración y puesta en marcha en un servidor sin interfaz gráfica
Dado que el servidor no posee interfaz gráfica, no se puede abrir un navegador en él para continuar con la configuración. Por lo tanto, lo que se busca hacer es volver a conectarse al servidor mediante SSH, pero deberá usarse algunas opciones adicionales en el comando. El comando que va a ejecutar vinculará y abrirá una conexión a la que se puede acceder localmente en nuestra máquina principal. Hay que asegurarse de saber la dirección IP de su servidor plex. En caso de no conocerla se deberá utilizar el comando ip.
 
Como podemos ver, el servidor está ubicado en 172.16.1.187. Se procederá iniciar sesión nuevamente en el servidor mediante SSH con diferentes opciones en el comando. Cambie el comando para que se ajuste a su usuario y a la dirección IP de su servidor.

ssh usuario@dirección.ip.del.servidor -L 8888:localhost:32400

% ssh jeff@172.16.1.187 -L 8888:localhost:32400

