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
## Useful Commands
* sudo yum install httpd  
installs httpd  
* sudo systemctl enable httpd  
enables httpd  
* sudo systemctl start httpd  
starts httpd  
* systemctl status httpd  
checks the status of httpd  
* sudo firewall-cmd --zone=public --add-port=80/tcp --permanent  
adds port 80 tcp  
* sudo firewall-cmd --zone=public --add-port=443/tcp --permanent  
adds port 443 tcp  
* sudo firewall-cmd --reload  
reloads the firewall  

### Syslog web01
* dnf install rsyslog  
used to install syslog  
* sudo vi /etc/rsyslog.d/sec350.conf  
this will create a new file that you must add the following into `user.notice @172.16.50.5` then restart the service.  
* sudo systemctl restart rsyslog  
restarts syslog  
* logger -t test TESTFROMWEB01TOLOG01  
sends test to log01  



# log01
## Useful Commands
* sudo firewall-cmd --get-active zones  
gets active zones of the firewall  
* sudo firewall-cmd --zone=public --add-port=514/tcp --permanent  
adds port 514 tcp  
* sudo firewall-cmd --zone=public --add-port=514/udp --permanent  
adds port 514 udp  
* sudo firewall-cmd --reload  
reloads firewall  

### Syslog log01
* systemctl status rsyslog  
check if rsyslog is running  
* sudo vi /etc/rsyslog.conf  
this takes you into a file where you need to uncomment the two lines under `# Provides UDP syslog reception` and `# Provides TCP syslog reception`. This allows for the syslog to work.  
* sudo systemctl restart rsyslog  
restarts syslog  
* netstat -tupan | grep 514  
used to check if syslog is running on the right ports  
* sudo tail -f /var/log/messages  
displays recent log messages  


