## Basic Cabling
Traveler: Default Gateway: 10.0.17.138 on WAN
Edge01: 3 Network Adapters (Make sure you pay attention to order!)
NGINX01: Default Gateway: 172.16.50.2 on DMZ
DHCP01: Default Gateway: 172.16.150.2 on LAN

## EDGE
### Base Configuration
conf

set system name-server 10.0.17.2

set system host-name edge-harry

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

### Ethernet Interface Setup

set interfaces ethernet eth0 description Sec350-WAN

set interfaces ethernet eth1 description Sec350-DMZ

set interfaces ethernet eth2 description Sec350-LAN

set interfaces ethernet eth0 address 10.0.17.138/24

set interfaces ethernet eth1 address 172.16.50.2/29

set interfaces ethernet eth2 address 172.16.150.2/24

### RIP Routing Setup

set protocols rip interface eth1

set protocols rip interface eth2

set protocols rip network 172.16.50.0/29

set protocols rip network 172.16.150.0/24

### NAT Rules

###Rule 10 - DMZ (172.16.50.0/29) to WAN

set nat source rule 10 description "NAT DMZ to WAN"

set nat source rule 10 outbound-interface eth0

set nat source rule 10 source address 172.16.50.0/29

set nat source rule 10 translation address masquerade

### Rule 20 - LAN (172.16.150.0/24) to WAN

set nat source rule 20 description "NAT LAN to WAN"

set nat source rule 20 outbound-interface eth0

set nat source rule 20 source address 172.16.150.0/24

set nat source rule 20 translation address masquerade

### Rule 30 - MGMT (172.16.200.0/28) to WAN

set nat source rule 30 description "MGMT to WAN"

set nat source rule 30 outbound-interface eth0

set nat source rule 30 source address 172.16.200.0/28

set nat source rule 30 translation address masquerade

### DNS Forwarding Configuration

set service dns forwarding allow-from 172.16.50.0/29

set service dns forwarding allow-from 172.16.150.0/24

set service dns forwarding allow-from 172.16.200.0/28

set service dns forwarding listen-address 172.16.50.2

set service dns forwarding listen-address 172.16.150.2

set service dns forwarding listen-address 172.16.200.2

set service dns forwarding system

commit

save


## NGINX

###  Networking Configuration 

cd /etc/netplan

sudo vi 00-installer-config.yaml


### Insert the following content:
![image](https://github.com/user-attachments/assets/e4b89127-14da-4ce8-b67a-58c7a7ce9723)


sudo netplan apply

sudo hostnamectl set-hostname NGINX01-harry



###  User Creation 


sudo adduser harry


sudo usermod -aG sudo harry


sudo passwd harry


### SSH Key User Config 

sudo adduser harry-jump

sudo mkdir -p /home/harry-jump/.ssh

sudo touch /home/harry-jump/.ssh/authorized_keys


sudo chmod 700 /home/harry-jump/.ssh

sudo chmod 600 /home/harry-jump/.ssh/authorized_keys

sudo chown -R harry-jump:harry-jump /home/harry-jump/.ssh

echo "harry-jump ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/harry-jump

# DO THIS AFTER EVERYTHING ELSE

### Port Forwarding NGINX

configure

set nat destination rule 10 inbound-interface eth0

set nat destination rule 10 translation address 172.16.50.3

set nat destination rule 10 translation port 80

set nat destination rule 10 protocol tcp

set nat destination rule 10 description "HTTP TO NGINX"

set nat destination rule 10 source port 80

commit

save



### Zone Interfaces

configure

set zone-policy zone WAN interface eth0

set zone-policy zone DMZ interface eth1

set zone-policy zone LAN interface eth2

commit

save



### Firewall WAN-to-DMZ Setup

configure

set firewall name WAN-to-DMZ default-action drop

set firewall name WAN-to-DMZ enable-default-log

set firewall name WAN-to-DMZ rule 10 action 'accept'

set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'

set firewall name WAN-to-DMZ rule 10 destination port 80,443

set firewall name WAN-to-DMZ rule 10 protocol tcp

set firewall name WAN-to-DMZ rule 10 description "access to web"

set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ

commit

save



### Firewall DMZ-to-WAN Setup

configure

set firewall name DMZ-to-WAN default-action drop

set firewall name DMZ-to-WAN enable-default-log

set firewall name DMZ-to-WAN rule 1 action accept

set firewall name DMZ-to-WAN rule 1 state establish 'enable'

set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN

commit

save



### Firewall LAN-to-WAN Setup 

configure

set firewall name LAN-to-WAN enable-default-log

set firewall name LAN-to-WAN rule 1 action accept

set zone-policy zone WAN from LAN firewall name LAN-to-WAN

commit

save



### Firewall WAN-to-LAN Setup 

set firewall name WAN-to-LAN default-action drop

set firewall name WAN-to-LAN enable-default-log

set firewall name WAN-to-LAN rule 10 state established enable

set firewall name WAN-to-LAN rule 10 action accept

set firewall name WAN-to-LAN rule 10 state related enable

set zone-policy zone LAN from WAN firewall name WAN-to-LAN

commit

save



### Firewall LAN-to-DMZ Setup 

configure

set firewall name LAN-to-DMZ default-action drop

set firewall name LAN-to-DMZ enable-default-log

set firewall name LAN-to-DMZ rule 10 action accept

set firewall name LAN-to-DMZ rule 10 source address 172.16.138.0/24

set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3

set firewall name LAN-to-DMZ rule 10 protocol tcp

set firewall name LAN-to-DMZ rule 10 destination port 80, 443

set firewall name LAN-to-DMZ rule 20 action accept

set firewall name LAN-to-DMZ rule 20 source address 172.16.138.10

set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29

set firewall name LAN-to-DMZ rule 20 destination port 22

set firewall name LAN-to-DMZ rule 20 protocol tcp

set firewall name LAN-to-DMZ rule 30 action accept

set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.4

set firewall name LAN-to-DMZ rule 30 destination port 1514,1515

set firewall name LAN-to-DMZ rule 30 protocol tcp

set firewall name LAN-to-DMZ rule 40 action accept

set firewall name LAN-to-DMZ rule 40 destination address 172.16.50.4

set firewall name LAN-to-DMZ rule 40 destination port 443

set firewall name LAN-to-DMZ rule 40 protocol tcp

set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ

commit

save


###  Firewall DMZ-to-LAN Setup 

set firewall name DMZ-to-LAN default-action drop

set firewall name DMZ-to-LAN enable-default-log

set firewall name DMZ-to-LAN rule 1 action accept

set firewall name DMZ-to-LAN rule 1 state establish enable

set firewall name DMZ-to-LAN rule 1 state related enable

set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN

commit

save




### NGINX Installation 


sudo apt update -y

sudo apt upgrade -y

sudo apt install -y nginx php-fpm

sudo systemctl enable nginx

sudo systemctl start nginx

sudo systemctl status nginx


### Web Page Creation

sudo rm -rf /var/www/html/*

sudo tee /var/www/html/index.html

![image](https://github.com/user-attachments/assets/ef01136d-6aa2-43d2-b856-8e9d6eec5b42)

sudo systemctl restart nginx

#DHCP
### Navigate to Netplan configuration directory
cd /etc/netplan
sudo vi 00-installer-config.yaml

### Insert the following Netplan configuration:
![image](https://github.com/user-attachments/assets/207f7d92-807b-49a7-8842-909183218dac)

### Apply Netplan configuration

sudo netplan apply


### Set the hostname

sudo hostnamectl set-hostname DHCP01-harry

### User Creation

sudo adduser harry

sudo usermod -aG sudo harry

sudo passwd harry


### SSH Key User Configuration

sudo adduser harry-jump

sudo mkdir -p /home/harry-jump/.ssh

sudo touch /home/harry-jump/.ssh/authorized_keys

sudo chmod 700 /home/harry-jump/.ssh

sudo chmod 600 /home/harry-jump/.ssh/authorized_keys

sudo chown -R harry-jump:harry-jump /home/harry-jump/.ssh



echo "harry-jump ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/harry-jump



### DHCP Installation & Setup

sudo apt update -y

sudo apt upgrade -y

sudo apt install -y isc-dhcp-server

sudo systemctl enable isc-dhcp-server

sudo systemctl start isc-dhcp-server

sudo systemctl status isc-dhcp-server



### Edit DHCP configuration

sudo vi /etc/dhcp/dhcpd.conf



### Insert this DHCP subnet configuration:

subnet 172.16.150.0 netmask 255.255.255.0 {

  range 172.16.150.100 172.16.150.150;

  option routers 172.16.150.2;

  option subnet-mask 255.255.255.0;

  option domain-name-servers 172.16.150.2;

}



### Identify your network interface

ip a  # locate ethernet header (e.g., ens160)



### Configure DHCP server interface

sudo vi /etc/default/isc-dhcp-server



### Update the following line with your interface

INTERFACESv4="ens160"



### Restart DHCP server to apply changes

sudo systemctl restart isc-dhcp-server

sudo systemctl status isc-dhcp-server



## Traveler 


![image](https://github.com/user-attachments/assets/77851923-96be-4241-a119-9055f567d09a)
ip is 10.0.17.38


