## Summary
In this lab, I will be configuring the following machines with proper hostnames, network connectivity, user accounts, and network/security services.

* **Rw01:** This is the “road warrior” Linux laptop. A computer that sits outside your organization's network
* **Fw01:** This is a vyos router/firewall that connects the SEC-350 (ISP), DMZ, and LAN networks
* **Web01:** This is the organization's CENTOS web server in the DMZ
* **Log01:** This is the organization’s CentOS log server (in DMZ for now)

## Step-by-step
### rw01
  * Secure default account by changing password
    ```
    passwd
    ```
  * Add sudo user and configure password
    ```
    sudo useradd <username> -G sudo
    sudo passwd <username>
    ```
  * Configure IP configuration (ip, mask, gateway etc.)  
    ```
    nmtui
    echo <hostname> > /etc/hostname
    ```
  * Configure IP route to direct certain traffic to the organization’s DMZ
    * 
### fw01
  * Add and set adapters in VSphere
  * Configure hostname
  * Configure IP address configuration per the 3 interfaces
  * Set default routing rules
  * Set DNS forwarding and forwarding rules
  * Set NAT rules
### web01
  * Add user, set password, add to sudo (wheel) group
  * Set hostname
  * Set IP configuration (static) including Gateway and DNS
  * Set firewall rules
  * Configure as a web server
  * Configure as rsyslog client
### log01
  * Add user, set password, add to sudo (wheel) group
  * Set hostname
  * Set IP configuration (static) including Gateway and DNS
  * Set firewall rules
  * Configure as rsyslog server