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

### <-- Networking Configuration -->

cd /etc/netplan

sudo vi 00-installer-config.yaml


### Insert the following content:
![image](https://github.com/user-attachments/assets/e4b89127-14da-4ce8-b67a-58c7a7ce9723)


sudo netplan apply

sudo hostnamectl set-hostname NGINX01-harry



### <-- User Creation -->


sudo adduser harry


sudo usermod -aG sudo harry


sudo passwd harry


### <-- SSH Key User Config -->

sudo adduser harry-jump

sudo mkdir -p /home/harry-jump/.ssh

sudo touch /home/harry-jump/.ssh/authorized_keys


sudo chmod 700 /home/harry-jump/.ssh

sudo chmod 600 /home/harry-jump/.ssh/authorized_keys

sudo chown -R harry-jump:harry-jump /home/harry-jump/.ssh

echo "harry-jump ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/harry-jump

### <-- NGINX Installation -->

sudo apt update -y

sudo apt upgrade -y

sudo apt install -y nginx php-fpm

sudo systemctl enable nginx

sudo systemctl start nginx

sudo systemctl status nginx


### <-- Web Page Creation -->

sudo rm -rf /var/www/html/*

sudo tee /var/www/html/index.html

![image](https://github.com/user-attachments/assets/ef01136d-6aa2-43d2-b856-8e9d6eec5b42)

sudo systemctl restart nginx

#DHCP
### Navigate to Netplan configuration directory
cd /etc/netplan
sudo vi 00-installer-config.yaml

### Insert the following Netplan configuration:
network:
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 172.16.150.3/24
      nameservers:
        addresses: [172.16.150.2]
      routes:
        - to: default
          via: 172.16.150.2
  version: 2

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

