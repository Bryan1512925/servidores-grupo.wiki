                                                                <p align="center">
    <img src="https://private-user-images.githubusercontent.com/192613022/408294326-98e3db15-c1e5-4b4f-a008-8b7c243846e8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzgyNzEzNDYsIm5iZiI6MTczODI3MTA0NiwicGF0aCI6Ii8xOTI2MTMwMjIvNDA4Mjk0MzI2LTk4ZTNkYjE1LWMxZTUtNGI0Zi1hMDA4LThiN2MyNDM4NDZlOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDEzMFQyMTA0MDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lYTBiYzMyMTFhMmRjYTgzYTBmYjkxMTNiMWMyMDM5MDMzZGE1OWNiMzlhNjI0MWNlMDAxODNkN2JlN2JjNzBiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.SagYV8D1Bg6pM4h9ht-mYnzomUi3u_7Neh58LA3DShU" alt="UCUENCATEC" width="370"/>
    <img src="https://private-user-images.githubusercontent.com/192613022/408294364-b9bc4c26-9e94-436f-839a-229a55e64bfc.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzgyNzEzNDYsIm5iZiI6MTczODI3MTA0NiwicGF0aCI6Ii8xOTI2MTMwMjIvNDA4Mjk0MzY0LWI5YmM0YzI2LTllOTQtNDM2Zi04MzlhLTIyOWE1NWU2NGJmYy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwMTMwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDEzMFQyMTA0MDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mMjA5MWU5ZDEzNDZiZTg2ZDgwN2Q0ZjgwZWQ1YjVlNzViNjJjZmFiODY0MzM0OWIzYzE4MjM3MjI5ZGJlNWIxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.UJrQHL1YSE_tj60Du42T8GXv2Y1F4JZ5Gm7l9JQkoRQ" alt="TEC.AZUAY" width="370"/>
</p>

<h1 align="center">Servidor DNS</h1>
 

*Un servidor de DNS es un software que utiliza una base de datos del tipo DNS. Su función principal es conectar los nombres de un dominio con las direcciones IPs de los servidores, lo que permitirá a los usuarios acceder sin necesidad de conocer las direcciones ip correspondientes.*
> **Cómo conectarse a la web mediante servidor DNS**
1. *Como primer paso para conectarse se debe asegurar que el servidor DNS se encuentre activo, para ello se ejecuta el siguiente comando:*

      > *sudo systemctl status named*

Se mostrará el mensaje que indica que el servidor se encuentra activo -> (active(running))

2. *Probar la resolución de nombres de forma local en el servidor*
      > nslookup bryan-dns.com 127.0.0.1

Si está funcionando correctamente se mostrará la ip que fue configurada para el dominio 

3. *Configurar los dispositivos para usar el servidor de DNS*

Se deberá editar el archivo de configuración de red -> > **sudo nano /etc/resolv.conf**
Agregar dentro del archivo nano la ip mediante -> **nameserver 192.168.1.10** , posteriormente guardar el archivo con ctrl + O y cerrarlo con ctrl + X.

> Para configurar en Windows es una forma distinta 
- Acceder a configuración > Red e Internet > Cambiar opciones del adaptador. Se deberá hacer click derecho en conexiones de red > Propiedades.
- Seleccionar protocolo de internet (TCP, IPV4) y hacer click en propiedades, modificar la configuración de la pestaña ''Usar las siguientes direcciones de servidor DNS'' e ingresar la ip colocada. Luego de ello darle a aceptar y guardar cambios.

- Para realizar el servicio de servidor DNS se lo hace de la siguiente manera: 

> Conectarse mediante el router:

Si se desea que todos los dispositivos de la red utilicen automaticamente el servidor de DNS, se lo configura de la siguiente manera ->

- Acceder a interfaz de administración del router en el navegador.
- Buscar la sección de configuración de DNS e ingresar la ip del servidor DNS como DNS primario.
- Guardar los cambios y reiniciar el router en caso de ser necesario.

> Una vez realizado dichos cambios se deberá de probar la conexión a la web para poder confirmar que los dispositivos estén correctamente configurados. 
Además, también de comprobar la resolución de nombres y prueba de conexión mediante los comandos: 

> nslookup google.com

> curl https://google.com

Si se encuentra todo configurado correctamente será posible ver el contenido del html de google.



# **Pasos utilizados para el servidor DNS**
> **Mediante un script en bash**

#!/bin/bash

# Variables

- DOMAIN=""

- IP=""

- CONFIG_DIR="/etc/grupo4-dns"

- ZONE_DIR="/var/named/grupo4-dns"

- NAMED_CONF="/etc/named.conf"

- SERVICE_NAME="named"
***
> # Función para instalar BIND
install_bind() {
    echo "Instalando BIND (DNS Server)..."

    yum install -y bind bind-utils

    if [ $? -eq 0 ]; then

        echo "BIND instalado correctamente."

    else
        echo "Error al instalar BIND."

        exit 1

    fi
}
***
> # Función para configurar el servidor DNS
configure_dns() {
    echo "Configurando el servidor DNS..."

    # Crear directorios de configuración

    mkdir -p $CONFIG_DIR

    mkdir -p $ZONE_DIR

    # Configurar named.conf

    cat > $NAMED_CONF <<EOF

options {
    directory "/var/named";

    listen-on port 53 { any; };

    allow-query     { any; };

    recursion yes;
};

include "$CONFIG_DIR/grupo4-dns.conf";
EOF

    # Configurar archivo de zona principal

    cat > $CONFIG_DIR/grupo4-dns.conf <<EOF

zone "$DOMAIN" {
    type master;

    file "$ZONE_DIR/$DOMAIN.zone";

};
EOF

    # Crear archivo de zona

    cat > $ZONE_DIR/$DOMAIN.zone <<EOF

\$TTL 1D
@       IN SOA  ns1.$DOMAIN. admin.$DOMAIN. (
                                        2023101001 ; serial
                                        8H         ; refresh
                                        4H         ; retry
                                        4W         ; expire
                                        1D )       ; minimum
@       IN NS   ns1.$DOMAIN.
@       IN A    $IP
ns1     IN A    $IP
*       IN A    $IP
EOF

    echo "Configuración del servidor DNS completada."
}

> # Función para iniciar el servidor DNS

start_dns() {
    echo "Iniciando el servidor DNS..."

    systemctl start $SERVICE_NAME

    systemctl enable $SERVICE_NAME

    if systemctl is-active --quiet $SERVICE_NAME; then
        echo "Servidor DNS iniciado correctamente."
    else
        echo "Error al iniciar el servidor DNS."
        exit 1
    fi
}

> # Función para agregar un nuevo dominio

add_domain() {
    read -p "Introduce el nombre del dominio: " NEW_DOMAIN

    read -p "Introduce la IP del dominio: " NEW_IP

   >  # Agregar zona al archivo de configuración
    cat >> $CONFIG_DIR/grupo4-dns.conf <<EOF

zone "$NEW_DOMAIN" {
    type master;
    file "$ZONE_DIR/$NEW_DOMAIN.zone";
};
EOF
 >  # Crear archivo de zona para el nuevo dominio

    cat > $ZONE_DIR/$NEW_DOMAIN.zone <<EOF

\$TTL 1D

@       IN SOA  ns1.$NEW_DOMAIN. admin.$NEW_DOMAIN. (

                                        2023101001 ; serial

                                        8H         ; refresh

                                        4H         ; retry

                                        4W         ; expire

                                        1D )       ; minimum

@       IN NS   ns1.$NEW_DOMAIN.

@       IN A    $NEW_IP

ns1     IN A    $NEW_IP

*       IN A    $NEW_IP

EOF

    echo "Dominio $NEW_DOMAIN agregado correctamente."

    systemctl restart $SERVICE_NAME
}

> # Función para mostrar el menú

show_menu() {
    while true; do
        echo ""
        echo "===== Bryan/grupo4 DNS Server ====="
        echo "1. Instalar y configurar servidor DNS"
        echo "2. Agregar un nuevo dominio"
        echo "3. Reiniciar servidor DNS"
        echo "4. Ver estado del servidor DNS"
        echo "5. Salir"
        read -p "Selecciona una opción: " OPTION

        case $OPTION in
            1)
                read -p "Introduce el nombre del dominio principal: " DOMAIN
                read -p "Introduce la IP del servidor: " IP

                install_bind

                configure_dns

                start_dns
                ;;
            2)
                add_domain
                ;;
            3)
                systemctl restart $SERVICE_NAME
                echo "Servidor DNS reiniciado."
                ;;
            4)
                systemctl status $SERVICE_NAME
                ;;
            5)
                echo "Saliendo..."
                exit 0
                ;;
            *)
                echo "Opción no válida. Inténtalo de nuevo."
                ;;
        esac
    done
}

> # Se debe verificar si el script se ejecuta como root

if [ "$EUID" -ne 0 ]; then

    echo "Este script debe ejecutarse como root."

    exit 1
fi

> # Mostrar el menú principal
show_menu

- *Instrucciones para usar el script* 
1. Guardar el script en un archivo del tipo .sh

2. Se configura el script para que sea ejecutable mediante el comando
> - chmod +x bryan-dns.sh

3.Ejecutar el script
> - ./bryan-dns.sh

4. El menu interactivo -> Se configura mediante seleccionar la opción para configurar e instalar el servidor DNS, posteriormente se introduce el dominio principal y la IP del Servidor. Se añaden nuevos dominios y usa opciones para reiniciar y estado del servidor.

**Como se caracteriza el servidor DNS:**
Posee 4 características diferentes que diferencian al servidor dns del resto 
- Facil de configurar, ya que solo es necesario un script
- Puede añadirse tantos dominios como se requieran
- La conectividad a la web es de forma inmediata
- El menú para gestionar el servidor DNS resulta ser muy práctico.

# Error al conectarse al servidor bloqueo por firewall
Hay una serie de comandos o pasos que pueden ayudar a solucionar un error en conexión de este tipo los cuales son: 

  - Paso 1: Verificar si el firewall se encuentra activo, para ello utilizar el comando:

>sudo systemctl status firewalld ; si el firewall se encuentra activo se verá la palabra active running , caso contrario activarlo con el comando; sudo systemctl start firewalld ; sudo systemctl enable firewalld 

 - Paso 2: Permitir el tráfico via DNS y HTTP; Para que el servidor funcione correctamente se debe permitir el tráfico en los puertos que estén relacionados.

> firewall-cmd --add-port=53/tcp --permanent

> firewall-cmd --add-port=53/udp --permanent

2.1 Permitir el tráfico HTTP y HTTPS:

> firewall-cmd --add-service=http --permanent

> firewall-cmd --add-service=https --permanent

- Paso 2.2 También se puede permitir el tráfico por SSH, es algo opcional pero también es lo recomendado.

> firewall-cmd --add-service=ssh --permanent

*Posteriormente se deberá recargar y verificar las reglas del firewall mediante los siguientes comandos, respectivamente:*

>firewall-cmd --reload 

>firewall-cmd --list-all.

Paso 2.3: Una vez configurado el firewall se deberá probar la conexión a red desde el servidor ; curl https://google.com

- En caso de que aun no se permita conectar a la web se deberá verificar que el servidor DNS se encuentre funcionando, que los puertos estén abiertos y revisar registros de firewall para evitar bloqueos, además de que en caso de estar en un router asegurarse que el tráfico esté permitido.

![DNSII](https://github.com/user-attachments/assets/9c76c0fd-e296-4c77-8a5c-0cd334327d36)

