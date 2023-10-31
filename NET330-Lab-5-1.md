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

### Network Topology
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/14447377-29db-40b2-9b4c-ad7d9672a6de)


## Step-by-step
* Configure Hospital Router
  * Enable Routing
  * Add VLANs to Router
  * Add IP addresses to VLAN interfaces
    ```
    en
    conf t
    ip routing
    vlan 100
    name Clinic
    int vlan 100
    ip addr 10.112.0.1 255.255.254.0
    ^C
    show int vlan 100
    copy run start
    ```
    * Repeat for lines 4 through 7 for each VLAN 
  * Configure trunk ports to connect to core switches
    ```
    int ran fa0/1-3
    switchport trunk encap dot1q
    switchport mode trunk
    switchport trunk allowed vlan add 100
    switchport trunk allowed vlan add 102
    switchport trunk allowed vlan add 104
    switchport trunk allowed vlan add 107
    ```

* Configure North-Core Switch (can copy to South Later)
  * Add VLANS
    ```
    en
    conf t
    vlan 100
    name Clinic
    ```
    * Repeat for all VLANs
  * Configure trunk ports to connect router and edge switch
    ```
    int ran fa0/1-2
    switchport mode trunk
    switchport trunk allowed vlan add 100
    switchport trunk allowed vlan add 102
    switchport trunk allowed vlan add 104
    switchport trunk allowed vlan add 107
    ```
* Configure North Wing Edge Switch (can copy to South later)
  * Assign 6 ports to Clinic
  * Assign 4 ports to Visitor
  * Assign 6 ports to Office
    ```
    int ran fa0/2-7
    switchport access vlan 100
    ```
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
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/6c8bc293-6754-41db-82de-c7e1fe0b2257)
  * SUBMISSION Screenshot of PC's on different subnets pinging one another
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/e5f9ba3e-7174-4f08-8dd0-cba0dd5830d8)

* Configure clients in North Wing Edge
  * You should now have DHCP working so it should be easy
  * Make sure connecting to the correct ports for the VLAN
  * SCREENSHOT: North PC pinging South PC
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/fde0105a-6396-4f12-aaca-b9851782b340)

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
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/b97befbd-0504-4fa1-beb6-bfddfa75f813)

* Bonus Activities
  * Finish South Wing
  * Configuring Counseling Center Edge Switch and clients
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/b607a2c6-96cb-41b4-8fa2-aa42a3dac1b5)
  * Add additional servers to data center (web...) and configure DNS records
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/d4a2735b-92b5-4be8-bebe-ac9dded63f8b)
  * Submit screenshots of any additional configuration
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/cc375c3f-bbf6-4384-9829-7a303b71455a)
