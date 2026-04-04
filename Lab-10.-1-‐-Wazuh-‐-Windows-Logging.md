## Useful Commands
### fw-mgmt
```
set firewall ipv4 name MGMT-to-LAN rule 30 action accept
set firewall ipv4 name MGMT-to-LAN rule 30 description “allow ad service ports”
set firewall ipv4 name MGMT-to-LAN rule 30 destination port “53,88,135,139,389,445,464,636,686,3268,49152-65535”
set firewall ipv4 name MGMT-to-LAN rule 30 protocol “tcp_udp”
set firewall ipv4 name MGMT-to-LAN rule 31 action accept
set firewall ipv4 name MGMT-to-LAN rule 31 description "allow dns ports" 
set firewall ipv4 name MGMT-to-LAN rule 31 destination port "53,88,123,137,138,389,636"
set firewall ipv4 name MGMT-to-LAN rule 31 protocol udp

set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 description "allow ad service ports"
set firewall ipv4 name LAN-to-MGMT rule 30 destination port "53,88,135,139,389,445,464,636,686,49152-65535,3268”
set firewall ipv4 name LAN-to-MGMT rule 30 tcp
set firewall ipv4 name LAN-to-MGMT rule 31 action accept
set firewall ipv4 name LAN-to-MGMT rule 31 description "allow dns service ports" 
set firewall ipv4 name LAN-to-MGMT rule 31 destination port "53,88,123,137,138,389,636"
set firewall ipv4 name LAN-to-MGMT rule 31 protocol udp
```

Allowing access for agent installation on fw-mgmt:
```
set firewall name MGMT-to-LAN rule 999 action accept
set firewall name MGMT-to-LAN rule 999 protocol all
set firewall name LAN-to-MGMT rule 999 action accept
set firewall name LAN-to-MGMT rule 999 protocol all
```

Allowing access for agent installation on fw01:
```
set firewall name WAN-to-LAN rule 999 action accept
set firewall name WAN-to-LAN rule 999 protocol all
set firewall name LAN-to-WAN rule 999 action accept
set firewall name LAN-to-WAN rule 999 protocol all
```