## Log01 setup:
1) recomment the lines within the /etc/rsyslog.conf file under "#provides udp syslog reeception" and the tcp portion as well
2) download the new log configuraiton file using wget, requires user to be in home directory (~)  

```
sudo wget http://10.0.17.3/sec350/03-sec350.conf
```

Move this file to /etc/rsyslog.d/ file folder ``` sudo mv 03-sec350.conf /etc/rsyslog.d ```  

---

#### NOTE: SELinux may be acting up, as it did for me in both the lab and the assessment. To fix remote-syslog not showing up on log:
```
sudo getenforce
```
   _if the output is "enforcing" this is the issue_
 
```
sudo setenforce 0
sudo service rsyslog restart
```
    
   _check /var/log/ to see if remote-syslog is there now_
#### Follow this link for help https://support.logz.io/hc/en-us/articles/209486429-Troubleshooting-Rsyslog-SELinux-configuration 

---

### Testing logging using web01:  
3) restart rsyslog service ``` sudo systemctl restart rsyslog ```
4) LOG01: ``` ls -lR --color /var/log/remote-syslog/ ```
5) WEB01: ``` logger -t test SEC350 Testing from Web01 to Log01 with Custom RsysLog Config ```  
**This will show up in the remote-syslog file location on log01**

## Web01 authpriv logging:  
5) On Web01, under /etc/rsyslog.d/sec350.conf ammend the file to include the line ``` authpriv.* @172.16.50.5 ``` directly under the previous line from lab01.  
6) Now attempt to ssh into web01 from rw01 two times, with the first attempt using the incorrect password: ``` ssh james@172.16.50.3 ```  
7) Take a look on log01 to see the incorrect logins: ``` ls -l /var/log/remote-syslog/web01-james ``` ``` cat /var/log/remote-syslog/web01-james/*sshd*.log ``` Note: the two stars around "sshd" allow you to segment that out without typing the date/timestamp of the file

## FW01 authpriv config:
8) adjust vyos config to send authentication messages from fw01 to log01  
``` 
configure
set system syslog host 172.16.50.5 facility authpriv level info  
commit  
save
```

## install tree  
``` yum install tree -y ```  
``` tree /var/log/remote-syslog ```  

## installing splunk:  
9) copy splunk from the webserver (10.0.17.3)  
``` wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm ```  
10) install splunk  
``` rpm -ivh splunk-8.0.5.rpm ```
11) start splunk  
``` cd /opt/splunk/bin ```  
``` ./splunk start --accept-liscense ```  
scroll through splunk's user agreement  
it will ask you to enter an admin username (james) and a password  
``` ./splunk enable boot-start ``` -- this enables splunk to start when the machine starts

## allow splunk's WebUI through the log01 firewall  
``` firewall-cmd --zone=public --add-port=8000/tcp --permanent ```   
``` systemctl restart firewalld.service ```  
``` systemctl start splunk ```  
You can now log in to splunk on rw01 _http://172.16.50.5:8000_

## Set up splunk:
Settings --> data inputs --> files and directories --> new local file and directory  
Name of file/dir: /var/log/remote-syslog  
change source from automatic to select: select linux_messages_syslog  
Change constant value to segment path, select segment #4
create new index called remote-syslog  
**Within splunk do a new search ``` index="remote-syslog" ```

## Enable SSH login on fw01
```
configure
set service ssh listen-address 10.0.17.120  
commit
save
```