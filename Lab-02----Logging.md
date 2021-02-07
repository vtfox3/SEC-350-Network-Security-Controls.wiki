## Log01 setup:
1) recomment the lines within the /etc/rsyslog.conf file under "#provides udp syslog reeception" and the tcp portion as well
2) download the new log configuraiton file using wget, requires user to be in home directory (~)  

```
sudo wget http://10.0.17.3/sec350/03-sec350.conf
```

Move this file to /etc/rsyslog.d/ file folder ``` sudo mv 03-sec350.conf /etc/rsyslog.d ```  

3) restart rsyslog service ``` sudo systemctl restart rsyslog ```
4) 