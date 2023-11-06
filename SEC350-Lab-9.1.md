## Summary
* Invoking an SSH connection from traveler to jump such that RDP connections in that tunnel are redirected to mgmt02
## Step-by-step
* Sources: https://www.tommycoolman.com/2021/08/10/securing-remote-desktop-with-ssh-tunneling/
* Allow RDP from DMZ to LAN and from LAN to MGMT. The destination address is the address of MGMT02  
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
* On traveler, you should now be able to use SSH tunneling to securely run an RDP connection. Open a command prompt and use the template below.
  * `ssh -L <local-port>:<remote-box-ip>:<rdp-port> <ssh-server-user>@<remote-network-public-ip>`
  * This uses the ssh command to forward all connections to the local host on the local port to the remote host on the remote port. It uses a remote SSH server instead of a local one. For this lab the command was:
    * `ssh -L 127.0.0.1:8888:172.16.200.11:3389 erik@10.0.17.111` 
  * Since all connections to 127.0.0.1:8888 are being forwarded to 172.16.200.11:3389, on traveler, run RDP and connect to 127.0.0.1:8888 and log in with your MGMT02 credentials
