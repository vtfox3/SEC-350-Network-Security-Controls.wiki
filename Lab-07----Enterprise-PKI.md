# FW-MGMT:
The lab says to configure this - but we already did this configuration previously. See [[Lab 06 -- Enterprise DNS]] for details. 

# CA:
In Vcenter, there's a new machine called "CA" -- this will be our certificate authority machine. This machine is running CentOS 7. 
### Setup of CA:
1) Ensure the network adapter are properly set so it reflects the following:
* Eth0 == MGMT
2) Provide the IP 172.16.200.12/28 (255.255.255.240 subnet) to this machine
3) Set the gateway to 172.16.200.2 and the DNS server to 172.16.200.11
3) Set the hostname to ca-james
4) Create a named user and give them root privileges ``` useradd james ``` ``` passwd james _password_ ``` ``` usermod -aG wheel james ```
5) Disable root from remote login: ``` sudo vi /etc/ssh/sshd_config ``` and change "#PermitRootLogin yes" to "PermitRootLogin no", then add/ modify the line ``` AllowUsers james ```

# Edge01:
1) Set firewall rules to allow udp and icmp to syslog
```
change the addresses in rule 10, 15, and 40 of DMZ-to-LAN to the ip of syslog01 -- 172.16.200.10
```
2) Add two new rules for DMZ-to-LAN
```
set firewall name DMZ-to-LAN rule 45 action accept
set firewall name DMZ-to-LAN rule 45 destination port 54
set firewall name DMZ-to-LAN rule 45 protocol tcp_udp

set firewall name DMZ-to-LAN rule 50 action accept
set firewall name DMZ-to-LAN rule 50 destination address 172.16.50.5
set firewall name DMZ-to-LAN rule 50 destination port 443
set firewall name DMZ-to-LAN rule 50 protocol tcp_udp
```
3) Add rule 5 to DMZ-to-WAN 
```
set firewall name DMZ-to-WAN rule 5 action accept
set firewall name DMZ-to-WAN rule 5 destination address 172.16.50.5
set firewall name DMZ-to-WAN rule 5 destination port 80
set firewall name DMZ-to-WAN rule 5 protocol tcp
```
4) Add rule 50 to LAN-to-DMZ
```
set firewall name LAN-to-DMZ rule 50 action accept
set firewall name LAN-to-DMZ rule 50 destination address 172.16.50.5
set firewall name LAN-to-DMZ rule 50 destination port 443
set firewall name LAN-to-DMZ rule 50 protocol tcp_udp
```
# FW-MGMT:

1) Create NAT rules that will for DMZ-to-MGMT
```
configure
set nat source rule 15 description “NAT FROM DMZ to MGMT”
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.200.10
set nat source rule 15 translation address masquerade
commit
save
```
2) Configure DNS forwarding
```
set service DNS forwarding listen-address 172.16.200.10
```
3) Add a rule to LAN-to-MGMT to allow for SSH from LAN
```
set firewall name LAN-to-MGMT rule 50 action accept
set firewall name LAN-to-MGMT rule 50 description "SSH from LAN to MGMT"
set firewall name LAN-to-MGMT rule 50 destination address 172.16.200.12
set firewall name LAN-to-MGMT rule 50 destination port 22
set firewall name LAN-to-MGMT rule 50 protocol tcp
```
