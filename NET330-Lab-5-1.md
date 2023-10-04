## Summary

## Inventory

### Network Table
Network Name | Network Address | Hosts | Subnet Mask | VLAN ID | Start Host | End Host | Gateway | DHCP Start | DHCP End |
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
Clinic | 10.112.0.0 | 300 | /23 | 100 | 10.112.0.1 | 10.112.1.254 | 10.112.0.1 | 10.112.0.50 | 10.112.1.50 |
Visitor | 10.112.2.0 | 300 | /23 | 102 | 10.112.2.1 | 10.112.3.254 | 10.112.2.1 | 10.112.2.50 | 10.112.3.50 | 
Office | 10.112.4.0 | 300 | /23 | 104 | 10.112.4.1 | 10.112.5.254 | 10.112.4.1 | 10.112.4.50 | 10.112.5.50 | 
Default | 10.112.6.0 | 150 | /24 | 1 | 10.112.6.1 | 10.112.6.254 | 10.112.6.1 | 10.112.6.50 | 10.112.6.200 |
Counseling | 10.112.7.0 | 150 | /24 | 107 | 10.112.7.1 | 10.112.7.254 | 10.112.7.1 | 10.112.7.50 | 10.112.7.200 |

## Step-by-step
* Configure Hospital Router
  * Enable Routing
  * Add VLANs to Router
  * Add IP addresses to VLAN interfaces
  * Configure trunk ports to connect to core switches
* Configure North-Core Switch (can copy to South Later)
  * Add VLANS
  * Configure trunk ports to connect router and edge switch
* Configure North Wing Edge Switch (can copy to South later)
  * Assign 6 ports to Clinic
  * Assign 4 ports to Visitor
  * Assign 6 ports to Office
  * Configure trunk port to connect core switch
* Configure Data-Center-Core switch
  * Only uses VLAN 1 (so minimal config required)
  * Connect Data-Center-Core to Router (Trunk not required on either side)
* Configure DHCP Server
  * Assign DHCP server proper address
  * Create DHCP pools for the client VLANs
  * Remember to turn DHCP Service "On" in the PT services window
  * Connect server to Data Center Core switch
  * To get DHCP working - don't forget "Helper"
  * SUBMISSION: Screenshot of a PC with proper DHCP address (config page in PT)
  * SUBMISSION Screenshot of PC's on different subnets pinging one another

* Configure clients in North Wing Edge
  * You should now have DHCP working so it should be easy
  * Make sure connecting to the correct ports for the VLAN
  * SCREENSHOT: North PC pinging South PC

* Configure DNS
  * Assign appropriate IP address to the DNS server
  * Connect to Data-Center-Core
  * Enable DNS services
  * Create A Records for your two servers:
    * ns.station-number-word.com (e.g. ns.twelve.com)
    * dhcp.station-number-word.com (e.g. dhcp.twelve.com)
  * Update DHCP server to assign DNS server to clients
  * Verify that clients can resolve server IP's
  * SUBMIT: Screenshot of successful DNS resolution

* Bonus Activities
  * Finish South Wing
  * Configuring Counseling Center Edge Switch and clients
  * Add additional servers to data center (web...) and configure DNS records
  * Submit screenshots of any additional configuration
## Deliverables