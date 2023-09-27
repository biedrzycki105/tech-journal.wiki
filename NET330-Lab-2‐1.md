## Summary


## Inventory
|VLAN|VLAN Name|Hosts Needed|Network|Netmask|Router|
|---|---|---|---|---|---|
|1|Mgmt|250|10.31.11.0|/24|10.31.11.1|
|100|FacStaff|200|10.31.10.0|/24|10.31.10.1|
|110|Student|450|10.31.8.0|/23|10.31.8.1|
|130|StuLab1|35|10.31.12.0|/26|10.31.12.1|
|140|StuLab2|35|10.31.12.64|/26|10.31.12.65|
|200|StuWireless|900|10.31.0.0|/22|10.31.0.1|
|210|FSWireless|650|10.31.4.0|/22|10.31.4.1|

## Step-by-step
* Edge Configuration - use the following guidelines:
  * Configure Edge Switches
    * Add vlans to the vlan database
      * 100 and 110 to all
      * 130 (Lab1) in East-02 switch only
      * 140 (Lab2) in West-02 switch only
    * All edge switches assigned VLAN 100 (FacStaff) on ports 4-12
    * All edge switches assigned VLAN 110 (Student) on ports 13-20
    * East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
    * West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24
    * ```
      vlan <vlan-number>
      name <vlan-name>
      int range fa0/<start-port>-<end-port>
      switchport access vlan <vlan-number>        
      ``` 
  * Configure End User Devices
    * Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
    * Assign Student PC's IP's from VLAN 110
    * Assign Lab PC's appropriate IP's
  * Connect Devices to Edge Switch
    * Connect devices with Copper to appropriate ports
  * Verification that Step 1 is complete:
    * Ping devices on same vlan and same switch
    * Not able to ping different vlans or different switch
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/e3e4b569-dc98-44d3-8f8a-2cfb74dc51f7)
* Configure Trunking
  * Configure trunk ports for Core switches
    * Add vlans 100, 110, 130, and 140 to the vlan database on Core Switches
    * Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate vlans
      ```
      conf t
      int ran fa0/1-2
      switchport trunk encap dot1q
      switchport mode trunk
      switchport trunk allowed vlan add <vlan-number>
      ```
  * Configure trunk ports for Edge switches
    * Configure FastEthernet 0/1 as trunk port for the appropriate vlans
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/2c54be5e-6d47-48aa-8b9b-dd7fff76a457)
* Connect Edge Switches to Core
  * Create Cross-over cable connection between edge switch and core switch trunk ports
  * Verification: You should now be able to ping between two systems on the same VLAN on different switches
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/d9862383-89d0-41a9-a82c-ac374899a0a4)

* Enable Routing
  * The Core Switches are multi-layer and can route
  * We will use the EAST-Core Switch as the Router
  * Enable routing on the the East-Core Switch
  * Assign the router addresses from the table in step 1 to:
    * VLANs 100,110,130, 140 to East-Core
    * `ip addr <ip-address x.x.x.x> <mask x.x.x.x>`
  * Verification: You should now be able to ping between two systems on different VLANs in EAST 
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/c83ad719-e069-4d69-9d81-bbd2d94abc74)

* Configure East-West Trunk
  * Configure Gigabit Ethernet 0/1 on both East and West core switches as trunk ports for defined vlans
  * Copper "cross-over" connector to connect those trunk ports
  * Verification: You should be able to ping between all devices!
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/8be16f16-30ad-41ea-97c9-c640f7554dd5)
 