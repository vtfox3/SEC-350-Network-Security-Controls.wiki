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
