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
set interfaces ethernet eth1 description 'sec350-mgmt',  
set nat source rule 30 description 'ngmt-lan',  
set nat source rule 30 outbound-interface 'eth0',  
set nat source rule 30 source address '172.16.200.0/20',  
set nat source rule 30 translation address 'masquerade',  
set protocols rip interface eth0  
set protocols rip network '172.16.200.0/20',  
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2  
set service dns forwarding allow-from '172.16.200.0/24',  
set service dns forwarding listen-address '172.16.200.2',  
set service ssh listen-address '0.0.0.0,  
set system host-name 'f2-mgmt-harry',  
set system name-server '172.16.150.2'  

fw-01

set interfaces ethernet eth0 address '10.0.17.138/24'  
set interfaces ethernet eth0 description 'SEC350-02-LMN'  
set interfaces ethernet eth1 address '172.16.50.2/29'  
set interfaces ethernet eth1 description 'HARRY-DMZ'  
set interfaces ethernet eth2 address '172.16.150.2/24'  
set interfaces ethernet eth2 description 'HARRY-LAN'  
set nat source rule 10 description 'NMT FROM DMZ to LAN'  
set nat source rule 10 outbound-interface 'eth0'  
set nat source rule 10 source address '172.16.50.0/29'  
set nat source rule 10 translation address 'Masquerade'  
set nat source rule 15 description 'NMTfromDMZtoLMN'  
set nat source rule 15 outbound-interface 'eth0'  
set nat source rule 15 source address '172.16.150.0/24'  
set nat source rule 15 translation address 'Masquerade'  
set nat source rule 30 description 'NMT FROM MGMT to LMN'  
set nat source rule 30 outbound-interface 'eth0'  
set nat source rule 30 source address '172.16.200.0/20'  
set nat source rule 30 translation address 'Masquerade'  
set protocols rip interface eth0  
set protocols rip interface eth2  
set protocols rip network '172.16.50.0/29'  
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  
set service dns forwarding allow-from '172.16.50.0/29'  
set service dns forwarding allow-from '172.16.150.0/24'  
set service dns forwarding listen-address '172.16.50.2'  
set service dns forwarding listen-address '172.16.150.2'  
set service dns forwarding listen-address '172.16.200.2'  
set service dns forwarding system  
set service ssh listen-address '0.0.0.0'  
set system host-name 'fw01-harry'  
set custom name-server '10.0.17.2'  