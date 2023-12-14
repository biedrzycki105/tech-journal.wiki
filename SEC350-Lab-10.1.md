## Summary
## Step-by-step

### Building a Domain and Adding a PC to it
* Install ADDS
  * On MGMT02
    * ```
      Add-WindowsFeature AD-Domain-Services
      Add-WindowsCapability –Online –Name "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"
      Install-ADDSForest -DomainName erik.local -InstallDNS
      Add-DnsServerPrimaryZone -NetworkID "172.16.200.0/28" -ReplicationScope "Domain"
      Add-DnsServerPrimaryZone -NetworkID "172.16.150.0/24" -ReplicationScope "Domain"
      ```
* Make and Apply VyOS Port Group
  * On FW-MGMT:
    * Make the port group
      * ```
        set firewall group port-group PORT-TCP-ADDS description "All TCP ports for Active Directory"
        set firewall group port-group PORT-TCP-ADDS port 53
        set firewall group port-group PORT-TCP-ADDS port 80
        set firewall group port-group PORT-TCP-ADDS port 88
        set firewall group port-group PORT-TCP-ADDS port 135
        set firewall group port-group PORT-TCP-ADDS port 137-138
        set firewall group port-group PORT-TCP-ADDS port 389
        set firewall group port-group PORT-TCP-ADDS port 443
        set firewall group port-group PORT-TCP-ADDS port 445
        set firewall group port-group PORT-TCP-ADDS port 464
        set firewall group port-group PORT-TCP-ADDS port 636
        set firewall group port-group PORT-TCP-ADDS port 3268-3269
        commit
        save

        set firewall group port-group PORT-UDP-ADDS description "All UDP ports for Active Directory"
        set firewall group port-group PORT-UDP-ADDS port 53
        set firewall group port-group PORT-UDP-ADDS port 80
        set firewall group port-group PORT-UDP-ADDS port 88
        set firewall group port-group PORT-UDP-ADDS port 135
        set firewall group port-group PORT-UDP-ADDS port 137-138
        set firewall group port-group PORT-UDP-ADDS port 389
        set firewall group port-group PORT-UDP-ADDS port 443
        set firewall group port-group PORT-UDP-ADDS port 445
        set firewall group port-group PORT-UDP-ADDS port 464
        set firewall group port-group PORT-UDP-ADDS port 636
        set firewall group port-group PORT-UDP-ADDS port 3268-3269
        commit
        save
        ```
    * Allow connections via all the ports in the port group from MGMT network to LAN
      * ```
        set firewall name MGMT-to-LAN
        ```


## Deliverables
### Deliverable 1
### Deliverable 2
### Deliverable 3
### Deliverable 4
### Deliverable 5
### Deliverable 6
### Deliverable 7
