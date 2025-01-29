Instalación y configuración del servidor Issabel
1. 
sudo yum update -y
sudo yum install -y wget
wget -O - http://repo.issabel.org/issabel4-netinstall.iso | sudo dd of=/dev/sdX bs=4M

sudo systemctl start firewalld
sudo systemctl enable firewalld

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








