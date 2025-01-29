**Listado de comandos para realizar la instalación y configuración de un servidor de correo en CentOS utilizando las herramientas de Postfix y Dovecot**

> 1. **Instalar los repositorios EPEL:**

- sudo yum install epel-release ---> El comando habilita al repositorio EPEL el cual contiene el software adicional y necesario para el funcionamiento del servidor, dicho software no viene incluido en los repositorios de Centos. 

***

> 2. **Instalar Postfix:``**

- sudo yum install postfix ---> Instala el servidor de correos MTA, el cual envía y recibe correos electrónicos 

> 2.1 Instalar Dovecot:´´´

- sudo yum install dovecot ---> Instala el servicio IMAP y POP3, el cual permite que los usuarios recuperen sus correos.

> 2.2 **Configurar Postfix**

Para editar la configuración del archivo Postfix se debe ingresar el comando

- sudo nano /etc/postfix/main.cf

Dentro del archivo nano de postfix se realiza una serie de comandos para configurarlo:

| bash |
> *myhostname = tu_dominio.com ---> Define el nombre del servidor, el cual debe coincidir con el dominio configurado anteriormente en el servidor.*

> *mydomain = tu_dominio.com ---> Especifica a que dominio pertenece el servidor*

> *myorigin = $mydomain ---> Define un dominio el cual servirá como dirección de remitente para los correos que se envien*

> *inet_interfaces = all ---> Indica que el servicio postfix escuchará a todas las interfaces de la red*

> *mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain ---> Indica cual es destino y permite que acepte correos de forma local*

2.3 **Configuración de dovecot, editar el archivo de configuración de Dovecot** 
Para realizar la configuracion de Dovecot hay una serie de comandos a realizarse:

| Dentro de la interfaz de bash se realiza |

sudo nano /etc/dovecot/dovecot.conf ---> El comando ingresa a la configuración del aplicativo dovecot.

- Seguido de ello se deben configurar los parámetros:

``bash
protocols = imap pop3 ---> Activa protocolos IMAP y POP3 
mail_location = maildir:~/Maildir ---> Define la ubicación de donde estarán los correos.
***
> 3. Para iniciar y habilitar los servicios se siguen los siguientes comandos:

sudo systemctl start postfix 
sudo systemctl enable postfix
sudo systemctl start dovecot
sudo systemctl enable dovecot

- Para configurar las opciones del firewall:
sudo firewall-cmd --add-service=smtp --permanent
sudo firewall-cmd --add-service=imap --permanent
sudo firewall-cmd --add-service=pop3 --permanent
sudo firewall-cmd --reload
***
> 4. Verifica y confirma que el servicio Postfix, Dovecot y s-nail estén correctamente instalados.
yum -y install postfix
yum -y install dovecot
Yum -y install s-nail

ping www.google.com
find postfix
find dovecot
cd /etc
clear
- ---> Prueba de conexión correcta a internet además de buscar los archivos de postfix y dovecot.

dnf -y install postfix
dnf -y install dovecot 

- *Algunas versiones utilizan dnf en lugar de utilizar yum*


cd /etc/postfix/
cp main.cf main.cf.orig
vim main.cf
- El comando cd y cp crean y mueven una copia de seguridad para el archivo

Una vez dentro del archivo main.cf:
-  myhostname = servercentos ---> Define cual es el nombre del servidor 

dominio :hostname
 - mydomain- centos9.org ---> Establece cual es el dominio del correo.

- myorigin 

- inet interfaces 

- inet interfaces - all 

- inet_protocols = ipv4 ---> Configura Postfix para que solo utilice IPV4

- mydestination-> con #
mydestination -> sin # ---> Modifica la lista de los dominios en los cuales el servidor aceptará correos.

- mynetworks =  192.166.0.0/16 ---> Especifica de manera mas clara que redes pueden enviar los correos.

home mailbox = Maildir/ -> Define de que forma los correos se almacenen en el formato Maildir.

- smtpd banner = Smyhostname ESMTP ---> Opción de personalización para el mensaje de bienvenida al servidor.

Al final del archivo se debe de añadir lo siguiente:
*disabled_verify_command = yes*

*smtpd helo required = yes*

 *message size limit = 10240000*

*#SMTP - configurar la forma de autenticación*

> Smtpd_sasl_type = dovecot

> smtpd sasl path = private/auth
smtnd sas auth enable = yes
smtpd sasi security options = noanonymous
smtpd_sasl local_domain = $myhostname
smtpd recipient restrictions = permit mynetworks, permit auth destination,
permit sasl authenticated, reject
Esc -> :wa
cambiar a red interna escribimos las direcciones
ifconfig
systemctl status dhcpd 
systemctl restart dhcpd
systemctl status named
systemctl status vsftpd
systemctl status httpd
systemctl enable --now postfix
añadir al firewall:
firewall-cmd --add-service=smtp
firewall-cmd --runtime-to-permanent
firewall-cmd --list-all
systemctl restart postfix 
Systemctl status postfix
clear
dovecot:
cd /etc/dovecot
ls
cat conf.d
1s 
cd conf.d
1s 
cd .. 
ls
vim dovecot.conf
dentro del archivo dovecot.conf:
linea 30 -> descomentar -> eliminar los ::
Esc -> :wq
cd conf.d
vim 10-auth.conf
dentro del 10-auth.conf: linea 10 -> descomentar ->disable_plaintext_auth = yes
linea 100 -› auth mechanisms = plain login
Esc ->wq
vim 10-mail.conf
dentro del 10-mail.conf:
linea 30 -> descomentar -> mail location = maildir: ~/Maildir
Esc -> :wa
vim 10-master.conf
dentro del 10-master.conf:
linea 107-109 -> descomentar
con espacios
agregar debajo del mode = 0666 lo siguiente:
user = postfix
group = postfix
Esc - > : wa
vim 10-ssl.conf
dentro del 10-ssl.conf:
linea -> ssl = yes
Esc -> wq
systemctl enable --now dovecot
systemctl status firewalld
activar pop y mapservice si corre el firewall- cdm --add-service={pop3, imap}
firewall-cmd -- runtime-to-permanent
firewall-cmd shutdown --list-all now
Ingresar como superusuario 
Configurar variables de entorno para el maildir
cd /etc
1s 
mkdir profile.c
echo 'export MAIL=$HOME/Maildir' »> /etc/profile.c/mail.sh clear
Añadir usuario:
useradd chichande
passwd chichande 
password: rodriguez
useradd chichande2
passwd chichande2
password: rodriguez2
su chichande 
su chichande2
contraseña: rodriguez2
su chichande 
contraseña: rodriguez
clear
su chichande
mail chichande@centos9.org
subject: Asunto1
to:
Este es el primer mensaje
salir -> ctrl + d
cd /home/chichande2
1s cd Maildir cd new
1s
cat "y lo que haya"
su chichande 
contraseña: rodriguez cd/home/ chichande
1s 
cd Maildir 
Cd new
ls
cat ” y lo que haya ”
