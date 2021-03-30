# Enterprise DNS
## MGMT01
1) Launch Windows Server Manager
 * Under Dashboard select "Add roles and features"
   * Add DNS -- default features will be applied during the setup process
2) Once DNS is installed, it should show up below "All Servers" -- open this pane and right-click the MGMT01-JAMES server and select "DNS Manager"
* Right-click on mgmt01-james within DNS Manager, and select the top option - "Configure a DNS Server"  
**The following are the steps through the wizard. After each selection press "Next" to continue**
  * Create a forward lookup zone
  * This server maintains the zone
  * Zone name = sec350.local
  * Create a new file with this file name
  * Do not allow dynamic updates
  * Yes, it should forward... + add ip of fw01/edge01 LAN interface (172.16.150.2) -- hit next then finish
* Right-click the sec350.local zone and select "New Host (A or AAA)" and add the following hosts:
  * mgmt01-james --> 172.16.200.11
  * edge01-james --> 172.16.150.2
  * syslog01-james --> 172.16.200.10
  * btv01-james --> 172.16.150.50
  * All other hosts 
* Now right click on "Reverse Lookup Zones" and choose "New Zone"
  * Primary zone
  * IPv4 Reverse Lookup Zone
  * Under "Network ID": 172.16.200.
  * All other settings after this are defaults, continue to Finish
* Select the dropdown for Reverse Lookup Zones --> and select the folder within it --> right-click within the folder and choose New Pointer (PTR)...
  * Add pointers for syslog01 and mgmt01 as they are both in the .200 zone. **Example:** (Host IP Address: 172.16.200.11) (Host name: mgmt01-james.sec350.local) -- host name is the fully qualified domain name so it has to include ".sec350.local" 
 
_**Repeat the creation of reverse zones and pointers to each host for all of the zones - DMZ and LAN**_  

3) Now, within network settings on mgmt01, change its DNS server to its own IP: 172.16.200.11, instead of the IP of edge01

---

# Edge01:
1) Make 2 new rules for LAN-to-DMZ
```
configure
set firewall name LAN-to-DMZ rule 30 action accept
set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.5 (web01)
set firewall name LAN-to-DMZ rule 30 destination port 22
set firewall name LAN-to-DMZ rule 30 protocol tcp 
commit
save
```
and 
```
set firewall name LAN-to-DMZ rule 40 action accept
set firewall name LAN-to-DMZ rule 40 description "DNS return"
set firewall name LAN-to-DMZ rule 40 destination
set firewall name LAN-to-DMZ rule 40 protocol tcp_udp
set firewall name LAN-to-DMZ rule 40 source address 172.16.200.11
set firewall name LAN-to-DMZ rule 40 source port 53 
```
2) Now make a new rule for DMZ-to-LAN
```
set firewall name DMZ-to-LAN rule 40 action accept
set firewall name DMZ-to-LAN rule 40 description "Outgoing DNS"
set firewall name DMZ-to-LAN rule 40 destination address 172.16.200.11
set firewall name DMZ-to-LAN rule 40 destination port 53
set firewall name DMZ-to-LAN rule 40 protocol tcp_udp
```
3) Set the services for Edge01:
```
set service dns forwarding domain sec350.local
set service dns forwarding domain sec350.local server 172.16.200.11

set service ssh listen-address 10.0.17.120
set service ssh listen-address 10.0.17.150
set service ssh port 22
```
# FW-MGMT
1) Make a new rule for LAN-to-MGMT
```
set firewall name LAN-to-MGMT rule 40 action accept
set firewall name LAN-to-MGMT rule 40 description "Outgoing DNS"
set firewall name LAN-to-MGMT rule 40 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 40 destination port 53
set firewall name LAN-to-MGMT rule 40 protocol tcp_udp
```
2) Set the services for FW-MGMT
```
set service dns forwarding domain sec350.local
set service dns forwarding domain sec350.local server 172.16.200.11 
set service dns forwarding listen-address 172.16.150.5
```