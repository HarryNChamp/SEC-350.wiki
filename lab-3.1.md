## Setting rip on fw01
* set protocols rip interface eth2
* set protocols rip network 172.16.50.0/29

## Setting rip on fw-mgmt
* set protocols rip interface eth0
* set protocols rip network '172.16.200.0/28'

To delete a protocol: delete protocols rip network '_insert subject here_'

Deliverable 7:

fw-mgmt

set interfaces ethernet eth0 address '172.16.150.3/24'  
set interfaces ethernet eth0 description 'sec350-lan',  
set interfaces ethernet eth1 address '172.16.200.2/28',  
set interfaces ethernet eth1 description 'sec350-ngmt',  
set nat source rule 30 description 'ngmt-lan',  
set nat source rule 30 outbound-interface 'eth0',  
set nat source rule 30 source address '172.16.200.0/20',  
set nat source rule 30 translation address 'masquerade',  
set protocols rip interface eth0  
set protocols rip network '172.16.200.0/20',  
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2  
set service dns forwarding allow-fron '172.16.200.0/24',  
set service dns forwarding listen-address '172.16.200.2',  
set service ssh listen-address '0.0.0.0,  
set system host-name 'f2-mgmt-harry',  
set system name-server '172.16.150.2'  