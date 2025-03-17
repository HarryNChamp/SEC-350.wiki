# **Technical Journal: Networking and Security Configurations**

## **Netplan Configuration in Ubuntu (SYS265 Reference)**
Netplan is the default network configuration tool for Ubuntu Server, providing a YAML-based configuration interface for managing network settings.

### **Steps to Configure Netplan**
1. **Locate the Netplan Configuration File**
   ```bash
   ls /etc/netplan/
Typically, the file is named 00-installer-config.yaml or 50-cloud-init.yaml.

Edit the Configuration File

sudo nano /etc/netplan/00-installer-config.yaml
Example configuration for a static IP:

yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
Apply the Configuration

sudo netplan apply
If issues arise, test the configuration before applying:

sudo netplan try
Port Forwarding and Firewall Adjustments for VyOS
VyOS is an open-source network OS used for routing, firewalling, and VPN configurations.

### Port Forwarding on VyOS
Port forwarding is useful for exposing internal services (like SSH, HTTP) to external clients.

### Enter Configuration Mode

configure
Set Up Destination NAT (Port Forwarding) Forward external TCP port 2222 to an internal SSH server (192.168.1.10:22).

set nat destination rule 10 description "SSH Port Forward"
set nat destination rule 10 destination port 2222
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 192.168.1.10
set nat destination rule 10 translation port 22
Commit and Save

commit
save
exit
Firewall Adjustments in VyOS
### Create a Firewall Rule to Allow SSH

set firewall name WAN-IN rule 20 action accept
set firewall name WAN-IN rule 20 description "Allow SSH Port Forward"
set firewall name WAN-IN rule 20 destination port 2222
set firewall name WAN-IN rule 20 protocol tcp
Apply the Firewall to the WAN Interface

set interfaces ethernet eth0 firewall in name WAN-IN
commit
save
exit
Creating a Passwordless User on a Jump Box
A jump box is a bastion host used to access internal network resources securely.

### Steps to Create a Passwordless User
### Create a New User

sudo adduser jumpuser
Set Passwordless Authentication

sudo passwd -d jumpuser
Grant sudo Access (Optional)

sudo usermod -aG sudo jumpuser
Ensure SSH Allows Passwordless Users Edit /etc/ssh/sshd_config:

sudo nano /etc/ssh/sshd_config
Ensure the following line exists:

PermitEmptyPasswords yes
Restart SSH

sudo systemctl restart ssh
Key-Based SSH Authentication to the Jump Box
Using SSH keys enhances security by eliminating password-based authentication.

Steps to Set Up Key-Based Authentication
Generate an SSH Key on Your Local Machine

ssh-keygen -t rsa -b 4096
Save the key in ~/.ssh/id_rsa and leave the passphrase empty for seamless login.

Copy the Public Key to the Jump Box

ssh-copy-id jumpuser@jumpbox-ip
Alternatively, manually copy:


cat ~/.ssh/id_rsa.pub | ssh jumpuser@jumpbox-ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
Ensure Proper Permissions on the Jump Box

chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
Disable Password Authentication for SSH Edit /etc/ssh/sshd_config on the jump box:

PasswordAuthentication no
Restart SSH

sudo systemctl restart ssh
Testing the Setup
Now, you should be able to SSH into the jump box without entering a password:

ssh jumpuser@jumpbox-ip