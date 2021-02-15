## Setting up RW01:  
1) make sure rw01 is on the correct network (SEC350-WAN) 
2) log into this machine using default credentials U:(champuser) P:(Ch@mpl@1n!21)
3) make a new user _adduser (yourname)_ and add a new (password)
4) in the top right, click the network button, edit network connections, wired connection 1  
  - IPv4 settings: Address - 10.0.17.20 | Netmask - 24 | Gateway - 10.0.17.2 | DNS 10.0.17.2  
## Configuring FW01:
1) Make sure the 3 network adapters are configured as follows:
  - NET1: WAN
  - NET2: DMZ
  - NET3: LAN
2) Configuring Hostname:

```
configure
set system host-name fw1-yourname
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
set interfaces ethernet eth0 description SEC350-WAN
commit
save
exit
```
5) Set default gateway and DNS server to SEC-350-Gateway Firewall (10.0.17.2), points WAN interface to the internet

```
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```
Try pinging Google.com

## Configuring WEB01
1) Ensure the network adapter is set to DMZ
2) Set hostname:
```
hostnamectl set-hostname web01-james -- this can also be done within NMTUI
```
3) Create sudo user
```
useradd james
passwd james
(password)
usermod -aG wheel james
``` 
4) Set IP information using NMTUI
- IPv4 address is that of the web01 DMZ address (172.16.50.3/29)
- Gateway and DNS are that of the DMZ interface on fw01 (172.16.50.2) for devices within the DMZ
- Within NMTUI, make sure to activate the ens192 connection

## NAT and DNS forewarding on FW01
```
configure
set nat source rule 10 description “NAT FROM DMZ to WAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```
DNS forewarding:
```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
commit
save 
```
## Configure log01
- Ensure log01 network adapter is on DMZ network
- Using NMTUI configure hostname 
- In NMTUI set IPv4 address to 172.16.50.5/29 and DNS + DHCP address to 172.16.50.2

## Configure httpd on web01:
```
sudo yum install httpd -y
systemctl start httpd
```
On web01 ensure that var/www/html/index.html exists

## Configure firewall on web01
```
firewall-cmd --state
firewall-cmd --zone=public --add-port=443/tcp --permanent
firewall-cmd --zone=public --add-port=80/tcp --permanent
```
## httpd on web01 from rw01
On rw01:
- edit connections --> wired connection 1 --> ipv4 settings --> routes
- address: 172.16.50.0 (allows for anything on the DMZ network) netmask: 255.255.255.248 gateway: 10.0.17.120 (wan ip)  
## Configure rsyslog on log01
```
firewall-cmd --zone=public --add-port=514/tcp --permanent
firewall-cmd --zone=public --add-port=514/udp --permanent
```
- traverse to /etc/rsyslog.conf file and uncomment the lines below "# provides udp syslog reception" and "# provides tcp syslog reception"
- Save and exit file
To check if rsyslog is listening:
```
sudo netstat -tupan | grep 514
```
## configure rsyslog on web01
create the file /etc/rsyslog.d/sec350.conf on web01  
within this file:
```
user.notice @172.16.50.5
```
The meaning of the line above: 
user=syslog facility  
notice=syslog priority  
@=UDP, @@ means TCP, so we are only going to send UDP  
172.16.50.5=Remote Syslog Server  

Test from web01 to log01:
- **WEB01** ``` sudo systemctl restart rsyslog ```  
``` logger -t test TestFromWeb01James ```   
- **LOG01** ``` sudo tail /var/log/messages ```

## rw01 --> SSH --> web01 --> SSH --> log01
Open rw01 terminal and ssh into web01 (ssh james@172.16.50.3)  
Then ssh into log01 (ssh james@172.16.50.5)
## DONE