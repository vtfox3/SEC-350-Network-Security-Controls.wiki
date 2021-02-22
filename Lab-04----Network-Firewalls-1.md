_Before starting this lab, ensure that:_  
_rw01 can ping and browse to web01_  
_web01 can ping wks01 (this worked without needing to set up a firewall rule for me)_  
_web01 can ping log01_  
_and log01 can ping web01 and wks01_ 
--- 

# Configuring fw01  

**1) Create and link firewall zones to the three interfaces:**
```
configure

set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2

commit
save
```
## WAN to DMZ
**2) Create firewalls from WAN to DMZ, and DMZ to WAN**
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
After doing this, try ```wget http://172.16.50.3/``` from rw01... this will fail. You can see the failed log by running ```tail /var/log/messages``` from fw01. The important info within the log will be DST (destination address) and DPT (destination port), in this case 172.16.50.3 and 80 respectively  
  
**3) Next, we're going to allow traffic from WAN to the DMZ/web01:**
```
configure

set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"

commit
save
```
After doing so, try ```wget http://172.16.50.3/``` from rw01... this will fail, again, as can be seen from ```tail /var/log/messages``` within fw01. This time the failure is due to another firewall rule. The next step will be to explicitly tell the DMZ-to-WAN fw to allow authorized connections from WAN back out.  

**4) To properly set this up, do the following:**
```
configure
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable
commit 
save
```

**5) DMZ and LAN traffic:**

We're going to create default firewalls for LAN and DMZ and link them to zone policies.
```
configure

set firewall name DMZ-to-LAN default-action drop
set firewall name DMZ-to-LAN enable-default-log

set firewall name LAN-to-DMZ default-action drop
set firewall name LAN-to-DMZ enable-default-log

commit
save
```
Then set zone policy
```
configure

set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ

commit
save
```
### Web01:
run ```logger -t testfw Web01-to-Log01``` to help debug why syslog traffic doesn't work between DMZ and LAN  
*note: web01 is on mgmt but fw01 doesn't know mgmt exists

## Back on fw01:
Check to see that fw01 dropped the traffic from web01:
```
cat /var/log/messages | grep --color DPT=514
```

**6) Now we can allow the traffic through:**
```
configure

set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 10 destination port 514
set firewall name DMZ-to-LAN rule 10 protocol udp

commit
save
```
After this, re-run the web01 test above, and check the logs on log01 to see if it was successful
```
sudo ls /var/log/remote-syslog/web01-james
sudo find /var/log/remote-syslog/web01-james -iname "*testfw*" -exec cat {} \;
```
## LAN to DMZ
As of right now, communication between LAN and DMZ is broken. Fix this by making a firewall and zone policy that allows wks01 to browse to web01.  

**7) Make a firewall rule on LAN-to-DMZ that allows port 80/tcp from LAN to web01**
```
configure

set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 10 destination port 80
set firewall name LAN-to-DMZ rule 10 protocol tcp
set firewall name LAN-to-DMZ rule 10 description "Allow LAN access to Web01 HTTP"

commit
save
```
and
```
set firewall name DMZ-to-LAN rule 1 action accept
set firewall name DMZ-to-LAN rule 1 state established enable

commit
save
```
## LAN to WAN
**8) Make a firewall rule for LAN-to-WAN**  
```
configure

set firewall name LAN-to-WAN default-action drop
set firewall name LAN-to-WAN enable-default-log

set firewall name LAN-to-WAN rule 1 action accept

commit
save
```
## WAN to LAN
**9) And another firewall rule for WAN-to-LAN**
```
configure

set firewall name WAN-to-LAN default-action drop
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 state established enable

set zone-policy zone WAN from LAN firewall name LAN-to-WAN
set zone-policy zone LAN from WAN firewall name WAN-to-LAN

commit 
save
```
# Configuring FW-MGMT:
**10) Create and configure zones and LAN-to-MGMT firewall rules on fw-mgmt:**
```
configure

set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1

set firewall name LAN-to-MGMT default-action drop
set firewall name LAN-to-MGMT enable-default-log
set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN

set firewall name LAN-to-MGMT rule 10 action accept
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 10 destination port 514
set firewall name LAN-to-MGMT rule 10 protocol udp

set firewall name LAN-to-MGMT rule 20 action accept
set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 20 protocol icmp

set firewall name LAN-to-MGMT rule 1 action accept
set firewall name LAN-to-MGMT rule 1 state established enable

commit
save
```
**11) Create a MGMT-to-LAN rule that allows MGMT to initiate any connection**
```
configure

set firewall name MGMT-to-LAN default-action drop
set firewall name MGMT-to-LAN enable-default-log
set firewall name MGMT-to-LAN rule 1 action accept

commit
save
```