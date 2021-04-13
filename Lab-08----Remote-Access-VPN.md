Before beginning this, ensure AD DS is installed on mgmt01. If you don't remember how to do this, refer to tech journal entry: https://github.com/vtfox3/tech-journal/wiki/9-1-2019-lab-2-ADDS . For step-by-step walkthrough click "WALKTHROUGH2" at the bottom of that page.  
  
**Before continuing make sure you have the following:** 
* A and PTR records for all systems on the network -- this should have been completed previously
* two new users created through AD DS -- can either be in the \users\ folder of active directory or within a new OU under the sec350.local domain -- one named user and one admin user that's part of the Domain Admins group

# Open VPN:
## On CA:
1. Create an empty Certificate Revocation List (CRL):
```
[root@ca-james ~] cd /etc/pki/
[root@ca-james ~] echo 1000 > CA/crlnumber
[root@ca-james ~] openssl ca -gencrl
```
2. Enable SSH access to edge01
```
vyos@edge01-james# set service ssh listen-adderess 172.16.150.2
[edit]
vyos@edge01-james# commit
[edit]
vyos@edge01-james# save
```
3. SSH into edge01 from SRV01 via powershell
```
PS C:\Users\Administrator> ssh vyos@edge01-james
```
4. Now create a new key and csr on edge01
```
vyos@edge01-james# sudo -i
vyos@edge01-james# pwd
/root
vyos@edge01-james# mkdir cert; cd cert
vyos@edge01-james:~/cert# pwd
/root/cert
vyos@edge01-james:~/cert# openssl req -new -newkey rsa:2048 -nodes -keyout fw01-james.key -out fw01-james.csr


Enter the following for the info incorporated into the certificate request:

US
Vermont
Burlington
Champlain College
SEC350
edge01-james
james.fox@mymail.champlain.edu
```
Refer to this lab if you need more assistance creating these files: https://github.com/vtfox3/SEC-350-Network-Security-Controls/wiki/Lab-07----Enterprise-PKI 
5. Now transfer the csr file from edge01 to your newcerts directory on CA. The directions say to scp but I couldn't get that to work for some reason, so here's how I fixed that:  
* cat edge01-james.csr file and highlight the contents of the file -- now right-click to copy
* Open another instance of powershell on srv01, ssh into james@ca-james.sec350.local
  * cd newcerts directory
  * vi edge01-james.csr to make a new file
  * right-click within this file to paste the contents of the file from edge01
  * save and exit 
6. On CA sign the edge01-james.csr file to make it a certificate
```
[root@ca-james newcerts]# openssl ca -in edge01-james.csr -out edge01-james.cert
```
Now transfer the contents of edge01-james.cert back to edge01 by copy-pasting into a new file named edge01-james.cert on edge01 machine (inverse of the process above)
7. On edge01 within /root/cert create a file containing cryptographic parameters for OpenVPN:
```
root@edge01-james:~/cert# openssl dhparam -out dh2048.pem 2048
```
This takes quite a long time to complete, so take a nap or something  

8. Copy cacert.pem, dh2048.pem, edge01-james.cert, edge01-james.key to /config/auth