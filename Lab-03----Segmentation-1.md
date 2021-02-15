## WKS1 setup:  
### Note, this is a windows machine. Make sure it's on the LAN network. 
1) Add a new named user account
2) Add a named admin account, "name-adm". To add to the local administrators group, select the admin user and change account type to administrator. 
3) Go to settings --> system --> about --> rename pc to "wks01-james" and restart pc to apply changes
4) Configure network settings accordingly:  
Ip address: 172.16.150.50  
Netmask: 255.255.255.0  
Gateway: 172.16.150.2  
DNS: 172.16.150.2  
---
## Configuration on FW01 for the LAN configuration:
```
configure
set nat source rule 15 description “NAT FROM DMZ to LAN”
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
commit
save
```
DNS forwarding:
```
set service DNS forwarding listen-address 172.16.150.2
set service DNS forwarding allow-from 172.16.150.0/24
commit
save 
```
This should now allow you to ping the LAN gateway (172.16.150.2)
---
## Configuring fw-mgmt
1) Set network adapter 1 to LAN and network adapter 2 to MGMT
2) 