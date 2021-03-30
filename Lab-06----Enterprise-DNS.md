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