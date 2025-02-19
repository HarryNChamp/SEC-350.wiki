## System Configuration Commands

```bash
sudo vi etc/rsyslog.conf  
logger -t test whattimeisit2  
sudo cat /var/log/syslog | grep whattimeisit  
ssh harry@172.16.50.3  
ssh harry@172.16.50.5  

Syslog Organization
nmtui  
sudo adduser harry  
sudo usermod -aG sudo harry  
sudo passwd champuser  

NAT forwarding to firewall
set nat source rule 20 description "NAT FROM DMZ to WAN"  
set nat source rule 20 outbound-interface eth0  
set nat source rule 20 source address 172.16.150.0/24  
set nat source rule 20 translation address masquerade  
set service dns forwarding listen-address 172.16.150.2  
commit save  

FW01 logging events
set system syslog host 172.16.50.5 facility authpriv level info  
commit save  
exit  

repo_file=/etc/yum.repos.d/CentOS-Base.repo  
cp ${repo_file} ~/CentOS-Base.repo.backup  
sudo sed -i s/mirrorlist.centos.org/vault.centos.org/ ${repo_file}  
sudo sed -i s/mirror.centos.org/vault.centos.org/ ${repo_file}  
sudo yum clean all  
sudo yum install tree  
cd /var/log/remote-syslog/fw1-East  
clear  
tree  
cat 2025.02.03.login.log | grep FAILED  

