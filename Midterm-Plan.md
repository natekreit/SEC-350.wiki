# To-Do's
* All systems have an accurate hostname  
* All Linux systems have a named sudo user  
* The two new Ubuntu systems do not have a host firewall enabled, this is ok (for now)  
* wks01 and mgmt01 surf the web  
* wks01 and mgmt01 navigate to nginx01  
* mgmt01 ssh’s to nginx01  
* nginx01 and dhcp01 have wazuh agents installed and connect to wazuh  
* nginx01 has a custom web page (practice this on jump)  
* traveler navigates to nginx01's custom test page via edge01's WAN IP address  
* Traveler performs ssh key-based authentication with jump. Traveler is a Windows box, but ssh on powershell is nearly exactly the same as Linux to include   * key generation.  You will need to add a new public key to authorized_keys.  
* dhcp01 serves a pool of dhcp addresses to the LAN from .100 to .150.  
* wks01 uses dhcp addressing  


## nginx fw rules
```
set firewall ipv4 name WAN-to-DMZ rule 11
set firewall ipv4 name WAN-to-DMZ rule 11 action accept
set firewall ipv4 name WAN-to-DMZ rule 11 description "Allow HTTP from WAN to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 11 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 11 destination port 80
set firewall ipv4 name WAN-to-DMZ rule 11 protocol tcp
commit
save
```

## Passwordless login from windows to ubuntu
1. Windows commands
```
ssh-keygen -t ed25519 -C "email@address"
sftp user@172.16.150.10
put id_ed25519.pub
```

2. Ubuntu commands
`cat id_ed25519.pub > .ssh/authorized_keys`

3. SSH with passwordless login