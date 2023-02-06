## Create a Domain Controller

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
* Login to ESXi Host

### Step-by-step
* Create a VM with the following specs:
  * 2 CPU
  * 4 GB RAM
  * 90 GB Storage (Thin Provisioned)
  * CD/ROM Drive: Datastore ISO > datastore-super27/ISOs/SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO
* Go through Windows Server 2019 install wizard
* Reboot
* You will see a prompt to enter a new Administrator password. Instead, use Ctrl+Shift+F3 to boot into Audit Mode. Audit Mode allows you to customize your computer, add applications and device drivers, and test your computer in a Windows environment. It will look like this:
  * ![image](https://user-images.githubusercontent.com/90063737/216848177-cf1fd9d8-3144-4f9c-a4c9-5f4949f431cb.png)
