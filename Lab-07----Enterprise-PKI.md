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

# FW-MGMT:
1) Allow SRV01 to SSH to DMZ machines by creating a rule that allows SSH from LAN to MGMT:
```
configure
set firewall name DMZ-to-MGMT rule 10 action accept
set firewall name DMZ-to-MGMT rule 10 description "SSH from DMZ to MGMT"
set firewall name DMZ-to-MGMT rule 10 destination address 172.16.200.11
set firewall name DMZ-to-MGMT rule 10 destination port 22
set firewall name DMZ-to-MGMT rule 10 protocol tcp 
commit
save
```
2) Create NAT rules that will for DMZ-to-MGMT
```
configure
set nat source rule 15 description “NAT FROM DMZ to MGMT”
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.200.11
set nat source rule 15 translation address masquerade
commit
save
```
3) Configure DNS forwarding
```
set service DNS forwarding listen-address 172.16.200.11
```