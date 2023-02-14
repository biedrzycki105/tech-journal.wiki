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
  * vCenter installed
* Login to ESXi Host

### Step-by-Step
* Log into your domain controller as a domain admin. In Active Directory Users and Computers, create the following OUs and create a Service Account named vcenterldap:
  * ![image](https://user-images.githubusercontent.com/90063737/217563403-b6d70ee6-6285-46f1-8c82-f82915da1db1.png)
* The next thing we want to do is 
#### Working Notes and Screenshots
* ![image](https://user-images.githubusercontent.com/90063737/217565909-73974d19-f609-4ea6-90f5-4c32a90dadac.png)
* ![image](https://user-images.githubusercontent.com/90063737/217573162-aa0b5a4d-16fe-4409-805c-5c398effd3a9.png)
* ![image](https://user-images.githubusercontent.com/90063737/217573830-7f2c27db-9fff-4883-8355-a3d4ba344a72.png)
* ![image](https://user-images.githubusercontent.com/90063737/217580299-760f797e-0854-4c93-9fe3-072c61809c0f.png)
* ![image](https://user-images.githubusercontent.com/90063737/217583314-2be1ad74-be92-424a-90ce-ee794e0fb899.png)






