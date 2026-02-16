## fw01 commands
1. WAN to DMZ
```
set firewall ipv4 name WAN-to-DMZ rule 1 description "allow established connections back out"
set firewall ipv4 name WAN-to-DMZ rule 1 action accept
set firewall ipv4 name WAN-to-DMZ rule 1 state established
commit
save
```  