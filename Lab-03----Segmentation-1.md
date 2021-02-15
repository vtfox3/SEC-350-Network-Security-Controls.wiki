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
2) Configuring Hostname:

```
configure
set system host-name fw-mgmt-yourname
commit
save
exit
```
3) Setting eth0 address: (Do this for eth1 and eth2, no need to delete interface dhcp for all of them as dhcp is only attached to eth0)

```
configure
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address [address]/[netmask]
commit
save
```
4) Set a description of that interface (do this for all interfaces)

```
configure
set interfaces ethernet eth0 description James-LAN
set interfaces ethernet eth1 description James-MGMT
commit
save
exit
```
5) Set default gateway and DNS server to SEC-350-Gateway Firewall (172.16.150.2), points WAN interface to the internet

```
configure
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 10.0.17.2
commit
save
```
DNS Forwarding:
```
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.50.0/28
commit
save 
```  

Try pinging Google.com  

---
## Log01:  
Since the DMZ is an awful place for a log server, we're gonna move it behind FW-MGMT to provide better protection.
1) Change the network adapter from DMZ to SEC350-MGMGT
2) Edit the IP address and default gateway of this machine 
```
IP: 172.16.200.10/28
Gateway: 172.16.200.2
DNS: 172.16.200.2
``` 
3) Create NAT source rules for MGMT (do this on fw-mgmt machine)
```
configure
set nat source rule 10 description “NAT FROM MGMT to LAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.200.0/28
set nat source rule 10 translation address masquerade
commit
save
```
4) DNS foreward on MGMT (do this on fw-mgmt machine)
```
set service DNS forwarding listen-address 172.16.200.2
set service DNS forwarding allow-from 172.16.200.0/28
commit
save 
```
This should now allow you to ping google.com and other nameservers from log01 from behind the mgmt firewall
---
## FW01 static route:
Since the route from log01, which is now behind the mgmt firewall, is unknown, anything not on the mgmt network doesn't have a direct connectioon to mgmt. To allow devices to communicate with mgmt, set a static route.
1) allow packets through the LAN interface on fw-mgmt:
```
set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
commit
save
```
---
## Reconfiguring logging on Web01
Since we moved log01 behind mgmt firewall, we need to change the IP address that web01 sends its log files to.
1) traverse to /etc/rsyslog.d and vi into the sec350.conf file. Change both IP addresses to ```172.16.200.10```
---
## Reconfigure logging on fw01
For the same reason, we have to change the IP that fw01 sends its logs to
```
configure
set system syslog host 172.16.200.10 facility authpriv level info
commit
save 
```
---
## Configure logging on fw-mgmt
This machine hasn't yet been given the ability to send logs, so repeat the same process as was done on fw01 as this is also a vyos machine.  
### Don't forget to restart rsyslog on all machines (log01, fw01, fw-mgmt, and web01)   
View log activity in log01's /var/log/remote-syslog using the tree command
---
## MGMT machine configuration:
1) Set  the network adapter to SEC350-MGMT
2) Set the hostname to mgmt01-james
3) Create a new user named "[name]-adm" and make it an administrator
4) IP Address: 172.16.200.11  
Netmask: 255.255.255.240  
Gateway & DNS: 172.16.200.2 
### This places the mgmt machine behind the mgmt firewall, which is behind fw01... extra protection 