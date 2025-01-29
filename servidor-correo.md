Claro! Aquí tienes los comandos básicos para instalar y configurar un servidor de correo en CentOS utilizando Postfix y Dovecot:

Instalar los repositorios EPEL:

```bash
> sudo yum install epel-release
Instalar Postfix:``

``bash
sudo yum install postfix
Instalar Dovecot:´´´

bash
sudo yum install dovecot
Configurar Postfix: Edita el archivo de configuración de Postfix:

bash
sudo nano /etc/postfix/main.cf
Asegúrate de configurar los siguientes parámetros:

bash
myhostname = tu_dominio.com
mydomain = tu_dominio.com
myorigin = $mydomain
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
Configurar Dovecot: Edita el archivo de configuración de Dovecot:

bash
sudo nano /etc/dovecot/dovecot.conf
Asegúrate de configurar los siguientes parámetros:

``bash
protocols = imap pop3
mail_location = maildir:~/Maildir
Iniciar y habilitar los servicios:

bash
sudo systemctl start postfix
sudo systemctl enable postfix
sudo systemctl start dovecot
sudo systemctl enable dovecot
Configurar el cortafuegos:

bash
sudo firewall-cmd --add-service=smtp --permanent
sudo firewall-cmd --add-service=imap --permanent
sudo firewall-cmd --add-service=pop3 --permanent
sudo firewall-cmd --reload
yum -y install postfix
yum -y install dovecot
Yum -y install s-nail

ping www.google.com
find postfix
find dovecot
cd /etc
clear

dnf -y install postfix
dnf -y install dovecot
1s
cd /etc/postfix/
1s
cp main.cf main.cf.orig
1s
vim main.cf
dentro del main.cf:
linea 95 -> myhostname -> borrar el # -> poner myhostname = servercentos
verificamos en otro cmd dominio :hostname
linea 102 -> mydomain →> borrar el # -> poner mydomain- centos9.org
linea 118 -> myorigin -> borarr el #
Jinea 135 -> inet interfaces -> comentar con#
linea 132 -> inet interfaces - all -› descomentar con #

linea 138 -> inet_protocols = ipv4
linea 183 -> mydestination-> poner el #
linea 184 -> mydestination -> borrar el #
linea 283-> mynetworks =  192.166.0.0/16
linea 438 -> home mailbox = Maildir/ -> borrar el #
linea 593 -> añadir -> smtpd banner = Smyhostname ESMTP
final del archivo añadir lo siguiente:
disabled_verify_command = yes
smtpd helo required = yes
message size limit = 10240000
#SMTP - configuración de autenticación
Smtpd_sasl_type = dovecot
smtpd sasl path = private/auth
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
