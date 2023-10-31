## Summary

## Prep
* We will be adding a server directly to the East-Core-Switch on the Mgmt VLAN (vlan 1)
* Using the "End Devices" objects, drag a Generic Server (3rd from left) to the left of the East Core Switch
* Give your server an IP address from your Mgmt VLAN subnet (I recommend 10.x.y.2) and set the Gateway to 10.x.y.1. Use "x.y." based on your VLAN Subnet table for the MGMT subnet
* Configure East-Core-Switch Fast Ethernet port 0/3 as an access port on VLAN 1
* Assign an IP address from your Mgmt VLAN Subnet to East Core Switch (use 10.x.y.1) . Refer to your Tech Journal or Lab 2-1 for the proper commands.
* Important NOTE: The MGMT VLAN is Vlan 1 - the default vlan on the switch. The VLAN 1 interface is disabled (shutdown) by default. From the VLAN 1 interface config in the CLI, you must issue the following command after you enter the IP address and mask:
  * ```
    int vlan 1
    ip addr 10.31.11.1 255.255.255.0
    no shut
    ```
* Connect your server (F0) to East Core on F0/3.
* You should be able to ping from your server to the router and other IP's on the network.
* Submit screenshot of successful ping
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/bae37475-2cd3-4a0f-9436-27452e007a99)

## Step-by-step

