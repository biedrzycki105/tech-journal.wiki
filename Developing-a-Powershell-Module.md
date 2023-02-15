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
  * VM Cloning script written
* Login to ESXi Host

### Step-by-step
* Using git
  * Install git and clone 
    * `sudo apt install git`
  * 

