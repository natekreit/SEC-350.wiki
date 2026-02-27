## Useful Commands  
### rw01
* `ip route del <Network-IP/CIDR-Subnet>`  
Removes a static route  

### fw1  
#### Setting up NAT port forwarding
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

#### Setup ssh through mgmt01
```
configure
delete service ssh listen-address 0.0.0.0
set service ssh listen-address 172.16.150.2
commit
save
```

### SSH Passwordless
Do this on rw01!  
```
sudo useradd [USERNAME]
ssh-keygen -t rsa ed25519 -C "USERNAME"
```  
At this point you need to copy the file from rw01 to jump. This is best done by using ssh on mgmt01 to have both rw01 and jump terminals for easy access to copy and paste.  