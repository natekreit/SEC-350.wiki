# Overview
For this lab you will be setting up four machines.
* rw01
* fw01
* web01
* log01

# rw01
## Useful Commands
* passwd  
used to change password  
* adduser [USERNAME]  
how to add a user in ubuntu  
* usermod -aG sudo [USERNAME]  
add user to sudoers  
* hostnamectl set-hostname [HOSTNAME]  
set hostname  
* ip a  
check ip address assignment  


# fw01 aka VYOS
## Useful Commands
### Hostname and IP address
* configure  
allows you to change configurations  
* set system host-name [HOSTNAME]  
sets hostname  
* commit  
makes changes  
* save  
saves changes  
* show interfaces  
displays interfaces  
* set interfaces ethernet ethX address IPADDRESS/MASK  
sets ip address  
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  
* setsystem name-server 10.0.17.2  
sets name server  

### NAT and DNS forwarding
* set nat source rule 10 description "NAT FROM DMZ to WAN"  
* set nat source rule 10 outbound-interface name eth0  
* set nat source rule 10 source address 172.16.50.0/29  
* set nat source rule 10 translation address masquerade  
sets up nat forwarding  

* set service dns forwarding listen-address 172.16.50.2  
* set service dns forwarding allow-from 172.16.50.0/29  
* set service dns forwarding system  
sets dns forwarding  




# web01

# log01

