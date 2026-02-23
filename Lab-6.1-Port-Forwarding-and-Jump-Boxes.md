## Useful Commands  
### rw01
* `ip route del <Network-IP/CIDR-Subnet>`  
Removes a static route  

### fw1  
#### setting up NAT port forwarding
```
configure
set nat destination rule 10 description HTTP->WEB01
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
commit
save
show nat destination rule 10
```