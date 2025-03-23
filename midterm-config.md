## EDGE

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
