                                                                 - SERVIDOR DE DNS

*Un servidor de DNS es un software que utiliza una base de datos del tipo DNS. Su función principal es conectar los nombres de un dominio con las direcciones IPs de los servidores, lo que permitirá a los usuarios acceder sin necesidad de conocer las direcciones ip correspondientes.*
> **Cómo conectarse a la web mediante servidor DNS**
1. *Como primer paso para conectarse se debe asegurar que el servidor DNS se encuentre activo, para ello se ejecuta el siguiente comando:*

      > *sudo systemctl status named*

Se mostrará el mensaje que indica que el servidor se encuentra activo -> (active(running))

2. *Probar la resolución de nombres de forma local en el servidor*
      > nslookup bryan-dns.com 127.0.0.1

Si está funcionando correctamente se mostrará la ip que fue configurada para el dominio 
3. *
- Para realizar el servicio de servidor DNS se lo hace de la siguiente manera: 

Para realizar una conexión via web existe una serie de pasos previos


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



