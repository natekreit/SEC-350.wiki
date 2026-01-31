### Deliverable 9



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

2. the changes to the web01 client to forward authentication events  

Make sure to capture any difficulties or observations as reflections  

