## Summary

The goal is to build the topology listed below with physical Cisco Catalyst switches.

## Inventory
### Equipment
* 3 Cisco Catalyst 3750G Multi-Layer Switches
* 3 Power Cables
* 1 Console Cable
* 4 Ethernet Cables
* 3 Foster Workstations
  * 1 to Console into switches and have Canvas/Lab materials
  * 2 to boot to kali with USB tokens - they will be your Clinic and Admin PCs
### Topology

![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/9611d5a8-e02a-4abc-b14b-23de70806355)


VLAN Name | VLAN # | Net/Mask | Default Gateway
-- | -- | -- | --
West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1
West Admin | 110 | 192.168.11.0/24 | 192.168.11.1
Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1
Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1
East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1
East Admin | 310 | 192.168.31.0/24 | 192.168.31.1
Yonder Clinic | 400 | 192.168.40.0/24 | 192.168.40.1
Yonder Admin | 410 | 192.168.41.0/24 | 192.168.41.1
Backbone (future) | 50 | 192.168.50.0/24 |  

## Step-by-step
* Configure the MLS (MultiLayer Switch)
  * Set hostname to proper name
    * `hostname West-MLS`
  * Needs layer 3
    * `ip routing`
  * Define appropriate VLANs
    * ```
      vlan 100
      name WestClinic
      vlan 110
      name WestAdmin
      ```
  * Create appropriate VLAN interfaces to act as the default gateway for the Distribution Area VLANs
    * ```
      int vlan 100
      ip addr 192.168.10.1 255.255.255.0
      ```
  * Configure 802.1q Encapsulation
    * ```
      int ran <interface-range>
      switchport trunk encap dot1q 
      ```
  * Configure trunk ports to the edge switches
    * ```
      int ran <interface-range>
      switchport mode trunk
      ```
  * Save Configuration
    * `copy run start`

* Configure North and South edge switches
  * Set hostname
  * Define appropriate VLANs
  * Assign access ports so that there are interfaces for both VLANs on switch
  * Configure Trunk Ports
  * Save Configuration
* Attach PCs to edge switches, use Foster workstations booted to Kali, and set the proper IP and subnet mask

## Deliverables
### Deliverable 1
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/54dff4fe-2e95-42d3-a7ff-daa98bd976f3)
