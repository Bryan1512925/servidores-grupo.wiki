<p align="center">
    <img src="https://private-user-images.githubusercontent.com/192613022/408294326-98e3db15-c1e5-4b4f-a008-8b7c243846e8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzgyNzEzNDYsIm5iZiI6MTczODI3MTA0NiwicGF0aCI6Ii8xOTI2MTMwMjIvNDA4Mjk0MzI2LTk4ZTNkYjE1LWMxZTUtNGI0Zi1hMDA4LThiN2MyNDM4NDZlOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDEzMFQyMTA0MDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lYTBiYzMyMTFhMmRjYTgzYTBmYjkxMTNiMWMyMDM5MDMzZGE1OWNiMzlhNjI0MWNlMDAxODNkN2JlN2JjNzBiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.SagYV8D1Bg6pM4h9ht-mYnzomUi3u_7Neh58LA3DShU" alt="UCUENCATEC" width="370"/>
    <img src="https://private-user-images.githubusercontent.com/192613022/408294364-b9bc4c26-9e94-436f-839a-229a55e64bfc.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzgyNzEzNDYsIm5iZiI6MTczODI3MTA0NiwicGF0aCI6Ii8xOTI2MTMwMjIvNDA4Mjk0MzY0LWI5YmM0YzI2LTllOTQtNDM2Zi04MzlhLTIyOWE1NWU2NGJmYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDEzMFQyMTA0MDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mMjA5MWU5ZDEzNDZiZTg2ZDgwN2Q0ZjgwZWQ1YjVlNzViNjJjZmFiODY0MzM0OWIzYzE4MjM3MjI5ZGJlNWIxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.UJrQHL1YSE_tj60Du42T8GXv2Y1F4JZ5Gm7l9JQkoRQ" alt="TEC.AZUAY" width="370"/>
</p>

<h1 align="center">Procedimiento seguido para configurar el servi</h1>


<h1 align="center">Servidor de Correo</h1>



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

*Smtpd_sasl_type = dovecot* 

*smtpd sasl path = private/auth*

*smtnd sas auth enable = yes*

*smtpd sasi security options = noanonymous*

*smtpd_sasl local_domain = $myhostname*

*smtpd recipient restrictions = permitir mynetworks, permitir auth destination*

*permit sasl authenticated, reject*

*Esc -> :wa*

- Se habilita la autenticación de SASL junto con Dovecot para que sea seguro enviar los correos.
- Restringe quien puede realizar envíos de correos desde el servidor.
- Evita mensajes que son anónimos y define un tamaño límite para los correos.

***
> 5. Para realizar el cambio a red interna se debe escribir los siguientes comandos: 

ifconfig

*systemctl status dhcpd*

*systemctl restart dhcpd*

*systemctl status named*

*systemctl status vsftpd*

*systemctl status httpd*

*systemctl enable --now postfix*

Verifica que funcionen correctamente los servicios de la red y los reinicia.

5.1 Para añadir el firewall:
*firewall-cmd --add-service=smtp*

*firewall-cmd --runtime-to-permanent*

*firewall-cmd --list-all*

*systemctl restart postfix *

*Systemctl status postfix*

*clear*
La lista de comandos reinicia el servicio Postfix y abre el puerto de SMPT en el firewall.

> 5.1 Configuración de Dovecot
dovecot:

*cd /etc/dovecot*
*vim dovecot.conf*
dentro del archivo dovecot.conf:
* Configura el servicio de dovecot para que posea la capacidad de manejar correos

vim 10-auth.conf
-> descomentar ->disable_plaintext_auth = yes
-› auth mechanisms = plain login
- Habilita la autenticación segura usando métodos de plain y login.

- vim 10-mail.conf

Una vez dentro del 10-mail.conf:
-> mail location = maildir: ~/Maildir
- Define una ubicación para los correos de Maildir.

vim 10-master.conf
- Dentro de 10-master.conf:
linea 107-109 -> descomentar

user = postfix

group = postfix

Permite que postfix puede autenticarse con Dovecot.

- vim 10-ssl.conf
Una vez dentro de 10-ssl.conf:
linea -> ssl = yes

> Habilita el modo de cifrado SSL en dovecot.

- systemctl enable --now dovecot
- systemctl status firewalld

---> Activa el nuevo archivo de dovecot y verifica cuál es el estado del firewall. 

- firewall- cdm --add-service={pop3, imap}
- firewall-cmd -- runtime-to-permanent
- firewall-cmd shutdown --list-all now

> Abre los puertos que sean necesarios para recibir correos 
***
> 6. Configurar variables del entorno para Maildir 
1. Se debe ngresar como superusuario 
2. Se procede a configurar variables de entorno para el maildir mediante los comandos: 
cd /etc
1s 
mkdir profile.c
echo 'export MAIL=$HOME/Maildir' »> /etc/profile.c/mail.sh clear ---> Este comando define la variable de mail para el almacenamiento de correos.

- Para añadir usuarios:

> useradd chichande
> passwd chichande
> password: 123cuatro
> useradd chichande2
> passwd chichande2
> password: prueba1
 
- Crea los usuarios para realizar el envío y recepción de correos. 

mail chichande@centos9.org
subject: Asunto1
to:
'' y lo que haya ''

> 6.1 Verificar la recepción del correo:

cd /home/chichande2

cd Maildir cd new

cat "y lo que haya"

Se utiliza dichos comandos para verificar que se recibió correctamente el correo. 

- Los siguientes servicios fueron utilizados para el servidor de correos:

1. Postfix -> Servicio el cual es quien maneja el envío de los correos.

2. Dovecot -> Servicio que permite recibir correos

3. Firewall -> Habilita los distintos puertos como SMTP, IMAP y POP3

4. Autenticación -> Se configura el servidor mediante SASL y Dovecot.

5. Comprobación Final -> Se crean los usuarios y se prueba el servidor mediante envío de correos

![SERVIDORDECORREO](https://github.com/user-attachments/assets/fb300d08-b14d-49c1-91ef-27470e0922d4)
