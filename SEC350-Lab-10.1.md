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
  * Powershell on WKS01 and MGMT02:
    * ```
      Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.11.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='172.16.200.10' WAZUH_REGISTRATION_SERVER='172.16.200.10' WAZUH_AGENT_GROUP='windows'
      NET START WazuhSvc 
      ```
    

## Deliverables
### Deliverable 1
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/5a241530-742c-4882-855d-552ac6c8c69f)
### Deliverable 2
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/281cf4ea-bdda-41c5-925d-de7298885a51)
### Deliverable 3
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/661aed9e-073e-46a6-a1d3-e2fc15e5a920)
### Deliverable 4
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/c594bde6-f9f9-4f05-8c10-8f83c38c6a01)
### Deliverable 5
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/e89c378a-2c73-44d1-9396-78615e036eb3)
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/4a351739-33fe-4c06-94a3-9d6770f4e690)
### Deliverable 6
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/89fedb5e-2365-4e36-a166-e63f03b11052)


