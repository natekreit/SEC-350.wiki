### Deliverable 9
How do you enhance the logs so that time stamp information is captured?  
Ubuntu Linux (rw01):  
Comment out the line `#$ActionFileDefaultTemplate RSYSLOG TraditionalFileFormat` in `/etc/rsyslog.conf`.  
Restart rsyslog with `sudo systemctl restart rsyslog`.  

CentOS 7 Linux (web01):  
Comment out the line `#module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")` in `/etc/rsyslog.conf`.  
Restart rsyslog with `sudo systemctl restart rsyslog`.  

CentOS 7 Linux (log01):  
Comment out the line `#$ActionFileDefaultTemplate RSYSLOG TraditionalFileFormat")` in `/etc/rsyslog.conf`.  
Restart rsyslog with `sudo systemctl restart rsyslog`.  


### Deliverable 10
Augment your vyos documentation to include:  
1. how to change a password  
* `passwd`  

2. how to turn on ssh and secure that ssh with rsa key based authentication.  
* `ssh-keygen`  
* `ssh-copy-id [USERNAME]@[IPofSERVERtoSSHto]`

3. Address how to log authpriv messages  
To log authpriv messages you must add a line to the configuration file. You must add `authpriv.* @172.16.50.5` to the sec350.conf file.  

Augment your rsyslog documentation to cover:  
1. the new drop in file configuration  
`cd /etc/rsyslog.d/`  
`sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`  
`systemctl restart rsyslog`  

2. the changes to the web01 client to forward authentication events  
You must add `authpriv.* @172.16.50.5` to the sec350.conf file.


