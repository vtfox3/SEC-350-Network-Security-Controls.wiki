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
set firewall name LAN-to-MGMT rule 50 action accept
set firewall name LAN-to-MGMT rule 50 description "SSH from LAN to MGMT"
set firewall name LAN-to-MGMT rule 50 destination address 172.16.200.12
set firewall name LAN-to-MGMT rule 50 destination port 22
set firewall name LAN-to-MGMT rule 50 protocol tcp 
commit
save
```