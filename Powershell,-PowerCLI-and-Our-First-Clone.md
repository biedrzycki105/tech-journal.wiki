## Powershell, PowerCLI and Our First Clone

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
* Login to ESXi Host

### Step-by-step
* Install Ansible, Powershell, and PowerCLI on your management box (xubuntu-wan)
  * Anisble:
    ```
    sudo apt install sshpass python3-paramiko git
    sudo apt-add-repository ppa:ansible/ansible
    sudo apt update
    sudo apt install ansible
    ansible --version
    ```
  * Powershell
    ```
    sudo snap install powershell --classic
    ```
  * PowerCLI
    ```
    pwsh
    Install-Module VMware.PowerCLI -Scope CurrentUser
    Get-Module VMware.PowerCLI -ListAvailable
    Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
    Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
    ```

* Write a Powershell script to make a linked clone of your domain controller, or use mine called [CloneFromProd.ps1](https://github.com/biedrzycki105/tech-journal/blob/74d799c47dba29ed02e8c469aea34a682ea53ed4/CloneFromProd.ps1)