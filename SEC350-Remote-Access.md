## Summary
* Setting up a WireGuard VPN via an Ansible playbook
https://www.tangramvision.com/blog/exploring-ansible-via-setting-up-a-wireguard-vpn#wireguard-server-setup
## Step-by-step
* Create an Ansible Controller
* Create firewall rules to allow ansible to SSH to each box
* Create vpn-inventory.yml file
  * This file will define `vyos`, `windows-peers`, `linux-peers` and the `vpn-server`. There will be vars set for each group. 
  * ```
    vpn-server:
      hosts:
        172.16.50.4:
          hostname: jump-erik
    vyos:
      hosts:
        172.16.150.2:
          hostname: edge01-erik
    linux-peers:
      hosts:
    windows-peers:
      hosts:
    
    vars:
      ansible_user: erik
      ansible_method: ssh
      ansible_ssh_port: ####
      ansible_ssh_pass: <use ansible vault>
    ```
* 
### Playbooks
* Wireguard Server Setup
  * Target: vpn-server
  * What this playbook needs to do:
    * Install Wireguard
    * Check if there is a key pair and create one if there isn't
    * 
* VyOS Port Forwarding
  * What this playbook needs to do:
    * Create a NAT destination rule that forwards all traffic on port 5050 (port I chose for VPN) to the VPN server (jump-erik) 
* Add Peer
  * Target: linux-peer
  * What this playbook needs to do:
    * Install Wireguard