## Install vCenter and Add a Datacenter

### Setup
* SuperMicro Server
  * 64GB RAM
  * 500GB Storage
  * ESXi Installed
* ESXi Host Configuration
  * ISO directory created with ISOs present
  * [[480-FW]] configured
  * [[Xubuntu]] box created
  * Windows Server ISO in ISOs folder
  * Configure Domain Controller w/ ADDS, DNS, DHCP
* Login to ESXi Host

### Step-by-Step
* Mount the ISO file to the CD/ROM drive on the **xubuntu-wan** machine. Go to Actions > Edit Settings > Datastore ISO > datastore1-super27/ISOs/VMware-VCSA-all-8.0.0-20519528.iso
* Log into **xubuntu-wan** and 