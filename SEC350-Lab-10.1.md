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
    * Allow connections via all the ports in the port group from LAN to MGMT
      * ```
        set firewall name LAN-to-MGMT rule 30 action accept
        set firewall name LAN-to-MGMT rule 30 description "Allow UDP ports for ADDS from LAN to MGMT"
        set firewall name LAN-to-MGMT rule 30 destination port-group PORT-UDP-ADDS
        set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.11
        set firewall name LAN-to-MGMT rule 30 destination protocol udp
        
        
        set firewall name LAN-to-MGMT rule 40 action accept
        set firewall name LAN-to-MGMT rule 40 description "Allow TCP ports for ADDS from LAN to MGMT"
        set firewall name LAN-to-MGMT rule 40 destination port-group PORT-TCP-ADDS
        set firewall name LAN-to-MGMT rule 40 destination address 172.16.200.11
        set firewall name LAN-to-MGMT rule 40 destination protocol tcp
        ```
* Add WKS01 as Wazuh Agent
  * Make sure to allow connections with destination 1514-1516/tcp and address 172.16.200.10 on all necessary firewalls (DMZ-to-LAN, LAN-to-MGMT)
  * Powershell on WKS01:
    * ```
      Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.11.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='windows'
      NET START WazuhSvc 
      ```
    

## Deliverables
### Deliverable 1
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/5a241530-742c-4882-855d-552ac6c8c69f)
### Deliverable 2
### Deliverable 3
### Deliverable 4
### Deliverable 5
### Deliverable 6
### Deliverable 7
