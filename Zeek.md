Install and use Zeek for monitoring network logs.

## Installation
```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null
sudo apt update
sudo apt install zeek
```

# Commands for log deliverables
## Deliverable 3
### edge01
```timeout 60 tcpdump -i eth2 -w /tmp/dns_capture.pcap port 53
scp /tmp/dns_capture.pcap <username>@172.16.50.6:/home/<username>/dns_capture.pcap
```
### mgmt01/zeek
```
/opt/zeek/bin/zeek -C -r /home/<username>/dns_capture.pcap policy/tuning/json-logs.zeek
cat dns.log | grep <wks01-IP> | grep google.com
```

## Deliverable 4
### edge01
```timeout 60 tcpdump -i eth0 -w /tmp/dns_capture.pcap port 80
scp /tmp/dns_capture.pcap <username>@172.16.50.6:/home/<username>/dns_capture.pcap
```
### mgmt01/zeek
```
/opt/zeek/bin/zeek -C -r /home/<username>/dns_capture.pcap policy/tuning/json-logs.zeek
cat http.log | grep <traveler-IP>
```

## Deliverable 5
### edge01
```timeout 60 tcpdump -i eth0 -w /tmp/dns_capture.pcap port 80
scp /tmp/dns_capture.pcap <username>@172.16.50.6:/home/<username>/dns_capture.pcap
```
### mgmt01/zeek
```
/opt/zeek/bin/zeek -C -r /home/<username>/dns_capture.pcap policy/tuning/json-logs.zeek
cat http.log | grep <edge01-WAN-IP>
```

## Deliverable 6
### edge01
```timeout 60 tcpdump -i eth0 -w /tmp/dns_capture.pcap port 22
scp /tmp/dns_capture.pcap <username>@172.16.50.6:/home/<username>/dns_capture.pcap
```
### mgmt01/zeek
```
/opt/zeek/bin/zeek -C -r /home/<username>/dns_capture.pcap policy/tuning/json-logs.zeek
cat ssh.log | grep <edge01-WAN-IP>
```

## Deliverable 7
### edge01
```timeout 60 tcpdump -i eth2 -w /tmp/dns_capture.pcap port 3389
scp /tmp/dns_capture.pcap <username>@172.16.50.6:/home/<username>/dns_capture.pcap
```
### mgmt01/zeek
```
/opt/zeek/bin/zeek -C -r /home/<username>/dns_capture.pcap policy/tuning/json-logs.zeek
cat rdp.log | grep <mgmt02-IP>
```