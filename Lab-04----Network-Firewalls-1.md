### _Before starting this lab, ensure that rw01 can ping and browse to web01, web01 can ping wks01 (this worked without needing to set up a firewall rule for me), web01 can ping log01, and log01 can ping web01 and wks01_  
---
# Configuring fw01
1) Create and link firewall zones to the three interfaces: 
```
configure
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
commit
save
```
## WAN to DMZ
2) Create firewalls from WAN to DMZ, and DMZ to WAN
```
configure
set firewall name WAN-to-DMZ default-action drop
set firewall name WAN-to-DMZ enable-default-log
set firewall name DMZ-to-WAN default-action drop
set firewall name DMZ-to-WAN enable-default-log

set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
commit
save
```