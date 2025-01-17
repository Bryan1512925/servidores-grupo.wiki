Welcome to the servidores-grupo wiki!
 
****servidor plex****
Descargar/Instalar Plex Media Server
Este es el servidor multimedia Plex actual en el momento de escribir este artículo. Puede encontrar la versión más actual en la página de descargas de Plex Media Center, que se encuentra [aquí.](https://www.plex.tv/media-server-downloads/#plex-media-server)


$ wget https://downloads.plex.tv/plex-media-server-new/1.23.4.4712-1f0ed4aea/redhat/plexmediaserver-1.23.4.4712-1f0ed4aea.x86_64.rpm
Esto habrá descargado el rpm de plexmediaserver en su sistema. Para instalarlo, utilizaremos el comando rpm -ivh . Debe utilizar sudo para hacerlo; de lo contrario, obtendrá un error de permiso denegado.

```bash
sudo rpm -ivh plexmediaserver-1.23.4.4712-1f0ed4aea.x86_64.rpm
```

 
¡Así de fácil! El servidor multimedia Plex ya está instalado en tu servidor sin interfaz gráfica. Habilitémoslo para que se inicie en el momento del arranque
$ sudo systemctl enable plexmediaserver.service
Puede comprobar el estado del servidor multimedia Plex emitiendo este comando.
```bash
$ systemctl status plexmediaserver.service 
```
Como medida preliminar antes de configurarlo, vamos a crear un directorio donde queremos almacenar nuestro contenido de plex fuera de nuestra carpeta de inicio. La razón para tenerlo fuera de la carpeta de inicio es que, de manera predeterminada, centOS solo permite que el propietario de la carpeta de inicio acceda a ella, no cualquier grupo. Por lo tanto, no queremos cambiar los permisos de toda nuestra carpeta de inicio. Podemos simplemente usar una carpeta fuera de nuestra carpeta de inicio y darle acceso a plex.

`$ sudo mkdir /plexmovies`
Ahora queremos agregar el usuario plex a nuestro grupo de usuarios y cambiar la propiedad para que plex pueda leer desde la carpeta.
```bash
$ sudo usermod -a -G jeff plex
Ese comando agrega plex al grupo “jeff”. Tu grupo será tu nombre de usuario a menos que hayas creado grupos separados específicamente```

Ahora cambiemos la propiedad y los permisos.
`$ sudo chown jeff:jeff /plexmovies/`
$ chmod 755 /plexmovies/
Dado que el usuario plex está en el grupo de usuarios, no deberíamos tener problemas para que plex encuentre nuestro contenido.

Para asegurarnos de que todos nuestros cambios se realicen y nuestra configuración se realice correctamente, reinicie plexmediaserver.service.

$ sudo systemctl restart plexmediaserver.service
Configuración y puesta en marcha en un servidor sin interfaz gráfica
Dado que nuestro servidor no tiene interfaz gráfica, no podemos abrir un navegador en él para continuar con la configuración. Por lo tanto, lo que queremos hacer es volver a conectarnos al servidor mediante SSH, pero usaremos algunas opciones adicionales en el comando. El comando que vamos a ejecutar vinculará y abrirá una conexión a la que podemos acceder localmente en nuestra máquina principal. Asegúrese de saber la dirección IP de su servidor plex. Si no la conoce, puede usar el comando ip para averiguarlo.
 
Como podemos ver, mi servidor está ubicado en 172.16.1.187. Voy a iniciar sesión nuevamente en el servidor mediante SSH con diferentes opciones en el comando. Cambie el comando para que se ajuste a su usuario y a la dirección IP de su servidor.

ssh usuario@dirección.ip.del.servidor -L 8888:localhost:32400

% ssh jeff@172.16.1.187 -L 8888:localhost:32400
