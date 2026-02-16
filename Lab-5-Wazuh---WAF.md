## fw01 commands
1. WAN to DMZ
```
set firewall ipv4 name WAN-to-DMZ rule 1 description "allow established connections back out"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
commit
save
```  

2. DMZ to WAN
```
set firewall ipv4 name DMZ-to-WAN rule 999 description "allow established connections back out"
set firewall ipv4 name DMZ-to-WAN rule 999 action accept
set firewall ipv4 name DMZ-to-WAN rule 999 source address 172.16.50.3
```