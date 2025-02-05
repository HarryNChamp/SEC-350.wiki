## Setting rip on fw01
* set protocols rip interface eth2
* set protocols rip network 172.16.50.0/29

## Setting rip on fw-mgmt
* set protocols rip interface eth0
* set protocols rip network '172.16.200.0/28'

To delete a protocol: delete protocols rip network '_insert subject here_'