## Ubuntu Server Base VM and Linked Clone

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
  * vCenter installed
  * CA Configured
    * `Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools`
    * `Install-ADcsCertificationAuthority -CACommonName "erik-dc1-ca" -CAType EnterpriseRootCA -KeyLength 2048 –HashAlgorithmName SHA256 –ValidityPeriod Years –ValidityPeriodUnits 5`
  * ADDS SSO configured on vCenter
  * Install Ansible, Powershell, PowerCLI on Xubuntu-WAN
* Login to ESXi Host

### Step-by-step
* SSH into ESXi Host and wget the Ubuntu Server ISO. Make sure to run the command from `/vmfs/volumes/<datastore>/ISOs`
  * `wget http://192.168.3.120:8000/ubuntu-22.04.1-live-server-amd64.iso`
* Manually build a base VM with the Ubuntu Server ISO. Sysprep the box using Devin's script. Power the box down and take a snapshot called `base`
  * [Create Ubuntu Server Base](https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server)
* By modifying the CloneFromProd.ps1 script, I made a new script for cloning from a base VM: [CloneFromBase.ps1](https://github.com/biedrzycki105/tech-journal/blob/aac9b9b360aeb27058fadee8221f9a6753e1f679/CloneFromBase.ps1)
