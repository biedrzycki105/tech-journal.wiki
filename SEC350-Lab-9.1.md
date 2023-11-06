## Summary
* Invoking an SSH connection from traveler to jump such that RDP connections in that tunnel are redirected to mgmt02
## Step-by-step
* On fw-mgmt:
  * ```
    set firewall name LAN-to-MGMT rule 10 description "Allow RDP from LAN to MGMT"
    set firewall name LAN-to-MGMT rule 10 action accept
    set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.11
    set firewall name LAN-to-MGMT rule 10 destination port 3389
    set firewall name LAN-to-MGMT rule 10 protocol tcp
    ```
* On edge01:
  * ```
    set firewall name DMZ-to-LAN rule 20 description "Allow RDP from LAN to MGMT"
    set firewall name DMZ-to-LAN rule 20 action accept
    set firewall name DMZ-to-LAN rule 20 destination address 172.16.200.11
    set firewall name DMZ-to-LAN rule 20 destination port 3389
    set firewall name DMZ-to-LAN rule 20 protocol tcp
    ```
