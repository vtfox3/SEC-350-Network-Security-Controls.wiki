# Startup:

## FW-MGMT:
See [[Lab 06 -- Enterprise DNS]] for details of previous config. 

## CA:
In Vcenter, there's a new machine called "CA" -- this will be our certificate authority machine. This machine is running CentOS 7. 
### Setup of CA:
1) Ensure the network adapter are properly set so it reflects the following:
* Eth0 == MGMT
2) Provide the IP 172.16.200.12/28 (255.255.255.240 subnet) to this machine
3) Set the gateway to 172.16.200.2 and the DNS server to 172.16.200.11
3) Set the hostname to ca-james
4) Create a named user and give them root privileges ``` useradd james ``` ``` passwd james _password_ ``` ``` usermod -aG wheel james ```
5) Disable root from remote login: ``` sudo vi /etc/ssh/sshd_config ``` and change "#PermitRootLogin yes" to "PermitRootLogin no", then add/ modify the line ``` AllowUsers james ```

## Edge01:
1) Set firewall rules to allow udp and icmp to syslog
```
change the addresses in rule 10, 15, and 40 of DMZ-to-LAN to the ip of syslog01 -- 172.16.200.10
```
2) Add two new rules for DMZ-to-LAN
```
set firewall name DMZ-to-LAN rule 45 action accept
set firewall name DMZ-to-LAN rule 45 destination port 54
set firewall name DMZ-to-LAN rule 45 protocol tcp_udp

set firewall name DMZ-to-LAN rule 50 action accept
set firewall name DMZ-to-LAN rule 50 destination address 172.16.50.5
set firewall name DMZ-to-LAN rule 50 destination port 443
set firewall name DMZ-to-LAN rule 50 protocol tcp_udp
```
3) Add rule 5 to DMZ-to-WAN 
```
set firewall name DMZ-to-WAN rule 5 action accept
set firewall name DMZ-to-WAN rule 5 destination port 80
set firewall name DMZ-to-WAN rule 5 protocol tcp
```
4) Add rule 50 to LAN-to-DMZ
```
set firewall name LAN-to-DMZ rule 50 action accept
set firewall name LAN-to-DMZ rule 50 destination address 172.16.50.5
set firewall name LAN-to-DMZ rule 50 destination port 443
set firewall name LAN-to-DMZ rule 50 protocol tcp_udp
```
## FW-MGMT:


2) Configure DNS forwarding
```
set service DNS forwarding listen-address 172.16.200.10
```
3) Add a rule to LAN-to-MGMT to allow for SSH from LAN
```
set firewall name LAN-to-MGMT rule 50 action accept
set firewall name LAN-to-MGMT rule 50 description "SSH from LAN to MGMT"
set firewall name LAN-to-MGMT rule 50 destination address 172.16.200.12
set firewall name LAN-to-MGMT rule 50 destination port 22
set firewall name LAN-to-MGMT rule 50 protocol tcp
```

# Creating a Certificate Authority on CA01!
1) traverse to /etc/pki/tls/misc as a root user
2) do the following: 
```
./CA -newca
[hit enter]
[enter a PEM passphrase of your choosing]
[For Country name, state, and city you know what to put]
[Organizaiton name] Champlain College
[Organizational Unit Name] SEC350
[Common Name] ca-james
```
## Web01
SSH into named user (james) Web01 from SRV01 via powershell - this is possible due to the firewall rules you put in place earlier
1) create a private key with passphrase for web01
```
openssl genrsa -aes257 -out web01.secure.key
[enter passphrase of your choosing for this key]
```

2) now, remove that passphrase :) are you happy your time was wasted??? no? good.
```
openssl rsa -in web01.secure.key -out web01.key
[enter that passphrase you just created, useful wasn't it?]
```
If you type "ls -l" you'll see both keys.  

3) create a certificate signing request - CSR - that will be sent to your CA
```
openssl req -new -key web01.key -out web01.csr
[Enter all of the same info as when you created the key (country, state etc.) except for the common name, which will be "web01-james" isntead]
```
Both the csr and private keys are encoded, to decode using openssl do the following - not necessary to this lab, just cool
```
openssl req -in web01.csr -noout -text
```

## Signing the CSR
Exit the SSH to web01  
Make a new folder within ./Documents/ titled "certs" or something like that
1) use scp to pull the web01.csr onto srv01
```
scp james@172.16.50.5:/home/james/web01.csr .
```
2) now scp that .csr file from srv01 to CA
```
scp web01.csr james@172.16.200.12:
```
on CA machine, move the web01.csr file to /etc/pki/CA/newcerts
3) on CA, you can now sign the cert using the following syntax:
```
openssl ca -in web01.csr -out web01.cert
```
now copy the cert to /home/james/ and delete all lines prior to ---BEGIN CERTIFICATE--- using VI
4) now scp web01.cert to srv01 -- do this from powershell on srv01
```
scp james@172.16.200.12:/home/james/web01.cert .
```
5) and scp the cert from srv01 to web01 -- do this from powershell on srv01
```
scp web01.cert james@172.16.50.5:
```
6) Back on CA, copy cacert.pem to /home/james/
```
*from /home/james # cp/etc/pki/CA/cacert.pem .
vi cacert.pem --> delete all lines leading up to ---BEGIN CERTIFICATE---
```
7) now copy cacert.pem to srv01 then from srv01 to web01 -- do this all on srv01
```
scp james@172.16.200.12:/home/james/cacert.pem .

scp cacert.pem james@172.16.50.5:
```
8) From web01 you can examine the cacert.pem file using the following:
```
openssl x509 -in cacert.pem -noout -text
```
# Web01 ssl
1) as a sudo user, install mod_ssl
2) as named user, make a directory /etc/httpd/ssl
3) copy all certs from ~ to /ssl/ directory
```
sudo cp cacert.pem web01.cert web01.key /etc/httpd/ssl/
```
4) change the permissions of the ssl directory
```
sudo chown -R root:apache /etc/httpd/ssl
sudo chmod 640 /etc/httpd/ssl/*
sudo ls -l /etc/httpd/ssl/
```
5) Within /etc/httpd/conf.d/ ``` sudo vi ``` "ssl.conf" and change the lines:  
```
SSLCertificateFile /etc/httpd/ssl/web01.cert
SSLCertificateKeyFile /etc/httpd/ssl/web01.key
SSLCertificateChainFile /etc/httpd/ssl/cacert.pem -- this one needs to be uncommented first
```
6) now we have to allow https through web01's firewall:
```
sudo firewall-cmd --zone=public --add-servic=http --permanent
sudo firewall-cmd --zone=public --add-servic=https --permanent
sudo firewall-cmd --reload
```
7) Now here's the tricky part: you've gotta get cacert.pem onto mgmt machine, the easiest way to do so is to download chrome via powershell on both srv01 and mgmt01, upload cacert.pem to your google drive from srv01, and download it from your drive onto mgmt01. To download chrome using powershell:
```
$LocalTempDir = $env:TEMP; $ChromeInstaller = "ChromeInstaller.exe"; (new-object    System.Net.WebClient).DownloadFile('http://dl.google.com/chrome/install/375.126/chrome_installer.exe', "$LocalTempDir\$ChromeInstaller"); & "$LocalTempDir\$ChromeInstaller" /silent /install; $Process2Monitor =  "ChromeInstaller"; Do { $ProcessesFound = Get-Process | ?{$Process2Monitor -contains $_.Name} | Select-Object -ExpandProperty Name; If ($ProcessesFound) { "Still running: $($ProcessesFound -join ', ')" | Write-Host; Start-Sleep -Seconds 2 } else { rm "$LocalTempDir\$ChromeInstaller" -ErrorAction SilentlyContinue -Verbose } } Until (!$ProcessesFound)

```
or follow this link: https://www.snel.com/support/install-chrome-in-windows-server/
8) on both mgmt01 and srv01, in the windows control panel search "manage computer certificates" 
* click "trusted root certification authority" --> right-click "certificates" --> "all tasks" --> import : import cacert.pem from browse, make sure to search by all file types in the bottom right
* all the rest of the settings are default. next until finish
* On both machines, edit C:\Windows\System32\drivers\etc\hosts and add:
```
172.16.50.5 web01-james
```
You should now be able to access https://web01-james/ from serv01

## CA config -- only allow ssh from srv01
1) ``` sudo vi /etc/ssh/sshd_config ``` and uncomment "PermitRootLogin yes" and change it to "no" 
2) below that, add the line ``` AllowUsers James ``` I believe I did this in an earlier lab but still
3) uncomment "Port 22" and add ``` Port 2022 ``` below it as well
4) Outside of sshd_config, edit firewall settings
```
sudo firewall-cmd --add-port=2022/tcp --permanent
sudo firewall-cmd --reload
sudo systemctl restart sshd
```