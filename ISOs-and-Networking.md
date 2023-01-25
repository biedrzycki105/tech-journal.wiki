## ISOs and Networking

### Summary
We are going to rename the default datastore and add a folder called **_ISOs_**. We are then going to use an SSH connection from a jump box to our ESXi host to pull ISOs into our ISOs folder. After having the proper ISOs, we are going to create and configure a virtual switch for our WAN with port groups.

### Setup
* SuperMicro Server
  * 64GB RAM
  * 500GB Storage
  * ESXi Installed
* Login to ESXi Host

### Step-by-step
* Renaming the datastore
  * After logging into the ESXi host, find the **_Storage_** tab on the left side of the screen and expand it. 
  * Right-click on the pre-existing datastore and click **_Rename_**. 
    * ![image](https://user-images.githubusercontent.com/90063737/214594143-6f163e79-9a67-453f-8bbb-a2692345ade6.png)
  * Rename the datastore to something unique to the ESXi host, like **_datastore1-super27_**
  * We are renaming our datastore so that if we have multiple ESXi hosts, we do not have multiple datastores called **_datastore1_**. It just saves a lot of work and confusion in the future and is generally a good practice to get into.  
* Adding **_ISOs_** Folder
  * In the **_Storage_** tab, click the datastore, and then open the _Datastore Browser_.
  * Select **_Create Directory_** and name the new directory **_ISOs_**.
    * ![image](https://user-images.githubusercontent.com/90063737/214594531-5bd56a8a-a8b6-43b0-b9d8-72acf345dcb2.png)
* Pulling ISOs into **_ISOs_**
  * Before creating an SSH connection, we need to allow SSH connections to the ESXi host. From the home page on the ESXi host, select **_Actions_ > _Services_ > _Enable Secure Shell (SSH)_**
    * ![image](https://user-images.githubusercontent.com/90063737/214598015-d3696d69-28fd-434a-b6a0-2985b1a725fe.png)
  * Using a jump box, start an SSH connection to the ESXi host with the command `ssh root@ESXI_HOST_IP`.
  * Navigate to the ISOs folder in the datastore and make that your present working directory
    * ![image](https://user-images.githubusercontent.com/90063737/214600078-d086d21d-cb90-44c7-a187-82573f2fa651.png)
  * From the jump box, open a browser and locate Devin's ISOs. Copy the link address to the ISO you need.
  * Return to the SSH session to your ESXi host. Use the command `wget LINK_TO_ISO`. You should be able to copy the link address of the ISO and paste it into the terminal
  * Repeat this process for whatever ISOs you need.
  * ![image](https://user-images.githubusercontent.com/90063737/214602509-41078c09-1793-4e4a-8331-89c88c1d69cb.png)
* Creating and Configuring A New Virtual Switch
  * From the left sidebar, select the **_Networking_** tab.
  * You should see a **_Virtual Switches_** tab. Select that tab, and then click **_Add standard virtual switch_**
    * ![image](https://user-images.githubusercontent.com/90063737/214604353-a9eb240a-52aa-402e-8f12-5d536fff90f4.png)
  * We are going to be using a virtual machine for our uplink, so we can remove that uplink NIC from our virtual switch
    * ![image](https://user-images.githubusercontent.com/90063737/214605466-fec14ba8-f36a-4f66-aa40-d0d83e122735.png)
  * Next we need to add a port group. Go to the **_Port Groups_** tab and select **_Add port group_**

 



