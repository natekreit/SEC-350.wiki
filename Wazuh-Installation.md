

## Steps  
1. curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i  
Installs wazuh  
2. Create a group for linux machines  
3. Create an agent for Web01  
  *1. Redhat/CentoS  
  *2. CentOS 6 or higher  
  *3. x86_64  
  *4. 172.16.200.10  
  *5. Linux  
  *6. Install chkconfig on web01  
    * sudo yum install chkconfig  
  *7. Use the commands it gives you on web01  
  *8. Start the agent with the commands given  