## Summary
## Step-by-step

### Building a Domain and Adding a PC to it
* Install ADDS
  * On MGMT02
    * ```
      Add-WindowsFeature AD-Domain-Services
      Add-WindowsCapability –Online –Name "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"
      Install-ADDSForest -DomainName erik.local -InstallDNS
      ```
* Make and Apply VyOS Port Group
  * On FW-MGMT:
    * Make the port group
```
firewall {
     group {
         port-group PORT-TCP-ADDS {
             description "All TCP ports for Active Directory"
             port 53
             port 80
             port 88
             port 135
             port 137-138
             port 389
             port 443
             port 445
             port 464
             port 636
             port 3268-3269
         }
         port-group PORT-UDP-ADDS {
             description "All UDP ports for Active Directory"
             port 53
             port 80
             port 88
             port 135
             port 137-138
             port 389
             port 443
             port 445
             port 464
             port 636
             port 3268-3269
         }
     }

```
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
        
        ```


## Deliverables