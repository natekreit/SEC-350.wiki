## fw01 Commands


1. Create and link firewall zones to interfaces (eth0, eth1, eth2)
```  
configure
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN interface eth0
set firewall zone DMZ interface eth1
set firewall zone LAN interface eth2
commit 
save
```

2. Create default drop and log rules across fw01
```
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ enable-default-log
set firewall ipv4 name DMZ-to-WAN enable-default-log
```

3. Assign Firewalls to Zones
```
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
commit 
save
```

4. Allow HTTP inbound
```
set firewall ipv4 name WAN-to-DMZ rule 10
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
commit
save
```

5. Allowing established connections out
```
set firewall ipv4 name DMZ-to-WAN rule 1 description "allow established connections back out"
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
commit
save
```

6. LAN and DMZ firewall traffic
```
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name LAN-to-DMZ enable-default-log
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name DMZ-to-LAN enable-default-log
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
commit
save
```

7. Setting Wazuh agent
```
set firewall ipv4 name DMZ-to-LAN rule 10 description "Wazuh from Agent"
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp

set firewall ipv4 name DMZ-to-LAN rule 1 description "allowing connections out"
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established

set firewall ipv4 name LAN-to-DMZ rule 1 description "allowing connections out"
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
```

8. Configure LAN to WAN Firewall
```
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN enable-default-log
set firewall zone WAN from LAN firewall name LAN-to-WAN
set firewall ipv4 name LAN-to-WAN rule 1 action accept
```

9. Configure WAN to LAN Firewall
```
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN enable-default-log
set firewall zone LAN from WAN firewall name WAN-to-LAN
set firewall ipv4 name WAN-to-LAN rule 1 description "allowing connections out"
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state related
set firewall ipv4 name WAN-to-LAN rule 1 state established
```

10. Configure LAN to DMZ Firewall
```
set firewall ipv4 name LAN-to-DMZ rule 10 description "allow 80/tcp from LAN to web01"
set firewall ipv4 name LAN-to-DMZ rule 10 action accept
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp

set firewall ipv4 name LAN-to-DMZ rule 20 description "allow 22/tcp from mgmt01 to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
```

## fw-mgmt01
1. Setting zones
```
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name LAN-to-MGMT default-log
set firewall ipv4 name MGMT-to-LAN default-log
set firewall zone LAN from MGMT firewall name MGMT-to-LAN
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
```

2. LAN to MGMT rules
```
set firewall ipv4 name LAN-to-MGMT rule 10 description "agent to wazuh server"
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514,1515
set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp

set firewall ipv4 name LAN-to-MGMT rule 20 description "MGMT to WAZUH ports 443 and 22"
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443,22
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp

set firewall ipv4 name LAN-to-MGMT rule 1 description "allowing connections out"
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
```

3. MGMT to LAN rules
```
set firewall ipv4 name MGMT-to-LAN rule 10 description "MGMT to LAN"
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
set firewall ipv4 name MGMT-to-LAN rule 10 destination address 172.16.150.0/24

set firewall ipv4 name MGMT-to-LAN rule 20 description "MGMT to DMZ"
set firewall ipv4 name MGMT-to-LAN rule 20 action accept
set firewall ipv4 name MGMT-to-LAN rule 20 destination address 172.16.50.0/29

set firewall ipv4 name MGMT-to-LAN rule 1 description "allowing connections out"
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 state established
```

### Other useful commands
`delete firewall name WAN-to-DMZ rule [RuleNumber]`  
Deletes firewall rule  
`show firewall ipv4 name WAN-to-DMZ`  
Shows firewall rules  