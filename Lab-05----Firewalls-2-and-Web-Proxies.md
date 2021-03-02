### Adding restrictions to web traffic, standardizing timestamps, and enhancing logging of failed firewall traffic to make analysis easier.
# FW1
1. ``` show system syslog host 172.16.200.10 ``` will display the rules set 
2. ``` set system syslog host 172.16.200.10 facility kern level debug ``` making the firewall deny traffic using the kern facility at debug level. **important!!! ADD THIS TO BOTH FW1 AND FW-MGMT MACHINES**
3. Make a rule on fw1 to allow web01 to update network time via WAN (port 123 UDP) 
``` 
configure
set firewall name DMZ-to-WAN rule 10 description "allow web01 to update network time"
set firewall name DMZ-to-WAN rule 10 action accept
set firewall name DMZ-to-WAN rule 10 destination address 172.16.50.3
set firewall name DMZ-to-WAN rule 10 destination port 123
set firewall name DMZ-to-WAN rule 10 protocol UDP
 
``` 

and allow established traffic from WAN to DMZ 

``` 
configure
set firewall name WAN-to-DMZ rule 1 action accept
set firewall name WAN-to-DMZ rule 1 state established enable
commit 
save 
```
---
# Configure Proxy01
1. Ensure proxy01's network adapter is set to SEC350-DMZ
2. Default username and pword are same as other machines
3. Make a named user account ``` useradd james ``` ``` passwd james ``` ``` usermod -aG wheel james ```
4. ``` nmtui ``` --> activate a connection. Then edit the connection, changing the ip address to 172.16.50.4/29, and the gateway and DNS to 172.16.50.2 Finally, change the hostname of the machine to "proxy01-james"
### on fw01:
allow temp HTTP traffic from proxy01 to WAN
```
set firewall name DMZ-to-WAN rule 20 description "Temp HTTP from proxy01 to WAN"
set firewall name DMZ-to-WAN rule 20 action accept
set firewall name DMZ-to-WAN rule 20 source address 172.16.50.4
set firewall name DMZ-to-WAN rule 20 destination port 80
set firewall name DMZ-to-WAN rule 20 protocol tcp
commit 
```
**_IMPORTANT: DO NOT SAVE, USE "EXIT DISCARD" WHEN DONE INSTALLING SQUID_**
### Back on Proxy01
Install squid onto this machine using the following commands:
```
sudo yum install squid -y
systemctl start squid.service
systemctl enable squid
firewall-cmd --add-service=squid --permanent
firewall--cmd --reload
```
After this is done, back on **fw01** you can "exit discard" to get rid of firewall rule 20, as it won't be needed anymore  
  
On proxy01, traverse to /etc/squid and make a backup of "squid.conf"
```
cp squid.conf squid.conf.bak
```
For squid.conf setup refer to this file: https://docs.google.com/document/d/1AXV6GOIA9EZyx_9M1miLH3z8FLJpR7MKBuS8j5pm-ng/edit  

5. Edit /etc/rsyslog.d/sec350.conf to contain:
```
user.notice @172.16.200.10
authpriv.* @172.16.200.10
local7.info @172.16.200.10
```

then ``` systemctl restart rsyslog ``` This will enable proxy01 to show up on log01's /var/log/remote-syslog directory

---
# Configure WEB01 to use proxy
6. In System Settings, go to Network and Internet, then to Proxy, and set the proxy address to 172.16.50.4 and the port to 3128  
### On fw01  
add a LAN-to-DMZ rule that sets the destination address to that of the proxy server's IP, and sets the destination port to the tcp port associated with squid
```
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall name LAN-to-DMZ rule 20 destination port 3128
set firewall name LAN-to-DMZ rule 20 protocol tcp
``` 
## On fw01:  
``` del firewall name LAN-to-WAN rule 1 ```

## On Web01 and log01:   
configure yum to use the DMZ based proxy server
```
sudo vi /etc/yum.conf

*Top lines of this file*

#SEC350
proxy=http://172.16.50.4:3128
```
then:
```
sudo vi /etc/yum.repos.d/CentOS-Base.repo

*Comment out all of the mirrorlist lines*
*uncomment Baseurl lines*
```
on both machines, run ``` yum clean all ``` and ``` yum search wireshark ```

## On Splunk:
* search: 172.16.200.10:8000/en-US/app/search/field_extractor  
* select ```sourcetype``` : ```linux_messages_syslog``` , and find an entry you wish to filter  
* Use regular expressions  
* Highlight the field you want to parse, name it, add extraction
  * ensure there's at least one other direction/firewall
* finish
* now do a new search ``` index="remote-syslog1" process=kernel ``` in the top left pane select "firewall_name", and select Top Values