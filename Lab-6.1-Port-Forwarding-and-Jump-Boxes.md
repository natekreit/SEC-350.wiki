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

### Jump configuration
<img width="987" height="325" alt="image" src="https://github.com/user-attachments/assets/822e74b4-e033-4d74-9ac6-a8d42b966eb5" />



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

### Port Forward TCP/22 > Jump
```
configure
set nat destination rule 15 description SSH>Jump
set nat destination rule 15 destination port 22
set nat destination rule 15 inbound-interface name eth0
set nat destination rule 15 protocol tcp
set nat destination rule 15 translation address 172.16.50.4
set nat destination rule 15 translation port 22
set firewall ipv4 name WAN-to-DMZ rule 15 action accept
set firewall ipv4 name WAN-to-DMZ rule 15 description "Allow SSH from WAN to Jump"
set firewall ipv4 name WAN-to-DMZ rule 15 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 15 destination port 22
set firewall ipv4 name WAN-to-DMZ rule 15 protocol tcp
commit
save
```

### Wazuh Agent on Jump
```
1. Choose the operating system: Debian/Ubuntu
2. Choose the architecture: x86_64
3. Wazuh server address: 172.16.200.11
4. Agent group: linux
5. Download the agent on mgmt01:  
curl -so wazuh-agent-4.3.11.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb
6. SCP the file onto Jump from mgmt01
scp wazuh-agent-4.3.11.deb nate-adm@172.16.50.4:/home/nate-adm
7. Start the agent on Jump
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl status wazuh-agent
```

## Reflection
The part of this lab that gave me the most trouble was the passwordless ssh. I was unsure how to do this at first due to not being able to directly connect to Jump from rw01. However, I overcame this by using the mgmt01 box to ssh between both Jump and rw01. My only other problem I had was when I was configuring the wazuh agent. I fat fingered the keyboard and typed the wrong address. After a few minutes of troubleshooting I figured this out and then figured out how to uninstall the agent so I could reinstall it the right way.