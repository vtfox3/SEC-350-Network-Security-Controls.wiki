### Adding restrictions to web traffic, standardizing timestamps, and enhancing logging of failed firewall traffic to make analysis easier.
# FW1
1. ``` show system syslog host 172.16.200.10 ``` will display the rules set 
2. ``` set system syslog host 172.16.200.10 facility kern level debug ``` making the firewall deny traffic using the kern facility at debug level. **important!!! ADD THIS TO BOTH FW1 AND FW-MGMT MACHINES**