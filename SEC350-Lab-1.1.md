## Summary
In this lab, I will be configuring the following machines with proper hostnames, network connectivity, user accounts, and network/security services.

* **Rw01:** This is the “road warrior” Linux laptop. A computer that sits outside your organization's network
* **Fw01:** This is a vyos router/firewall that connects the SEC-350 (ISP), DMZ, and LAN networks
* **Web01:** This is the organization's CentOS web server in the DMZ
* **Log01:** This is the organization’s CentOS log server (in DMZ for now)

## Step-by-step
### rw01
  * Secure default account by changing password
    `passwd`
  * Add sudo user and configure password
    * ```
      sudo useradd <username> -G sudo
      sudo passwd <username>
      ```
  * Configure IP configuration (ip, mask, gateway etc.)  
    * `nmtui`
      * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/c2ff4e96-e193-4be7-9994-0093bfa8b4c5)
    * `echo <hostname> > /etc/hostname`
  * Configure IP route to direct certain traffic to the organization’s DMZ
    * `nmtui`
      * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/41795ac9-fb9d-4649-a227-87e4b2ba898e)

### fw01
  * Add and set adapters in VSphere
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/fcc16e44-1abc-47e0-b8dd-49a9d455b352)
  * Enter global configuration mode
    * `conf`
  * Configure hostname
    * `set system host-name <hostname>`
  * Configure IP address configuration per the 3 interfaces
    * ```
      set interfaces ethernet <interface> address <x.x.x.x/x>
      set interfaces ethernet <interface> description <description>
      ```
  * Set static routing rule that says "when in doubt, send it out." Sets next hop as WAN interface.
    * `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
  * Set DNS forwarding and forwarding rules for DMZ
    * Listen for DNS requests on DMZ interface
      * `set service dns forwarding listen-address 172.16.50.2`
    * Allow DNS queries from DMZ network
      * `set service dns forwarding allow-from 172.16.50.0/29`
    * Forward all requests to the configured DNS server (10.0.17.2)
      * `set service dns forwarding system`
  * Set NAT rules to translate addresses on DMZ to addresses on WAN
    * ```
      set nat source rule 10 description "NAT FROM DMZ to WAN"
      set nat source rule 10 outbound-interface eth0
      set nat source rule 10 source address 172.16.50.0/29
      set nat source rule 10 translation address masquerade
      ```
### web01
  * Add user, set password, add to sudo (wheel) group
    * `useradd -G wheel -m <username>`
    * `passwd <username>`
  * Set hostname
    * `echo <hostname> > /etc/hostname`
  * Set IP configuration (static) including Gateway and DNS
    * `nmtui`
  * Set firewall rules
    * ```
      sudo firewall-cmd --allow-port 80/tcp --permanent
      sudo firewall-cmd --allow-port 443/tcp --permanent
      ```
  * Configure as a web server
    * `sudo apt install httpd`
  * Configure as rsyslog client
    * Create the `/etc/rsyslog.d/sec350.conf` file and add the proper information.
      * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/4c157544-d11f-49af-8404-6e257f11edeb)
    * Restart rsyslog service
      * `sudo systemctl restart rsyslog`

### log01
  * Add user, set password, add to sudo (wheel) group
    * `useradd -G wheel -m <username>`
    * `passwd <username>`
  * Set hostname
    * `echo <hostname> > /etc/hostname`
  * Set IP configuration (static) including Gateway and DNS
    * `nmtui`
  * Set firewall rules
    * ```
      sudo firewall-cmd --allow-port 514/tcp --permanent
      sudo firewall-cmd --allow-port 514/udp --permanent
      ```
  * Configure as rsyslog server
    * Edit the `/etc/rsyslog.conf` file and uncomment the following lines
      * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/0375a514-cdeb-4ce5-b0e8-9603f3be7bfb)


## Deliverables
### Deliverable 1
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/17b3c0b3-a9ed-4f59-ab74-6888f1ef9aef)
### Deliverable 2
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/e7fa120d-d0ae-41ab-8bd4-ce0086f72fe4)
### Deliverable 3
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/c911f982-8c6d-43ba-9fd7-3e9726539740)
### Deliverable 4
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/8b0372d6-54ac-420f-9c90-b9c6814ee61e)
### Deliverable 5
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/21649a80-48f2-4de5-8c8d-7f2019c27726)
### Deliverable 6
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/9d485a30-1f80-4334-a2ec-e2f60ab3eb17)
### Deliverable 7
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/591c0589-5874-4e70-8bb5-a86f32a2f75b)
### Deliverable 8
* ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/23587b71-ca14-430a-b702-aa0d0b09f900)
### Deliverable 9
* [[VyOS]]
### Deliverable 10
* [[rsyslog]]