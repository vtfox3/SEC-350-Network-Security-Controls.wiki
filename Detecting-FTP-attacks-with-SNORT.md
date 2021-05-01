## Pre-Setup
* Created network diagram
* 
---
## Setting up SRV01 as an FTP server:
* Install Web Server IIS on SRV01 using Server Manager
* Install FTP server using Server Manager
* Install [FileZilla](https://filezilla-project.org/) to test that FTP works

---
## Installing SNORT and peripherals:  
* Make sure you have a text editor installed
* Install [Snort](www.snort.org) and create an account so you can install the rules that correspond with the version of Snort you're installing
* Install [Npcap](www.nmap.org/npcap)
* Extract and move Snort rules into the \snort\rules folder

---
## Configuring SNORT
* Configure the snort.conf in /snort/etc:
  * Set HOME_NET (line 45) to the local IP - in our case, 172.16.150.5
  * Set EXTERNAL_NET (line 48) to anything other than HOME_NET - in our case, !$HOME_NET
  * Set DNS_SERVERS (line 51) to a DNS Server - in our case, $HOME_NET