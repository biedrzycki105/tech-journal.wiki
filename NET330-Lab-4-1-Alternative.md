## Summary
## Inventory
|Device Name|Device Type|Device Model|IP Address|
|---|---|---|---|
|Router0|Router|2811|192.168.1.1/24, 172.16.1.1/24|
|Switch0|Switch|2960-24TT|N/A|
|MGMT|Laptop|Laptop-PT|192.168.1.100|
|Remote|Laptop|Laptop-PT|172.16.1.100|
## Step-by-step
### Build Network
* Drag the appropriate devices into the Packet Tracer Workspace
* The Router is the Default Gateway for both networks
  * Assign IP 172.16.1.1/24 to the appropriate router interface
  * Assign IP 192.168.1.1/24 to the appropriate router interface
* Assign appropriate IP's, Gateway, and Subnet Mask to the laptops
* Also, add an ethernet cable from Local Laptop to the switch
* Once connected, laptops should be able to ping one another.
* Screenshot of Successful Ping (2 Points)
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/5b3fcee6-50fe-4529-954d-e53886df900c)
### Configure Switch Settings
* Configure Switch hostname as LastName-SWITCH
* Configure the message of the day as "Unauthorized access is forbidden"
* Configure the password for privileged mode access as "cisco". The password must be md5 encrypted
* Configure password encryption on the switch using the global configuration command
  * ```
    conf t
    hostname Biedrzycki-SWITCH
    banner motd #
    
    ```
* Configure CONSOLE access with the following settings :
  * Login enabled
  * Password : set-a-password
  * History size : 15 commands
  * Timeout : 6'45''
  * Synchronous logging 
  * ```
    
    ```
* Configure TELNET access with the following settings :
  * Login enabled
  * Password : set-a-password
  * History size : 15 commands
  * Timeout : 8'20''
  * Synchronous logging 

* Configure the IP address of the switch as 192.168.1.2/24 and it's default gateway IP (192.168.1.1)
```
int vlan 1
no shutdown
``` 
* Test telnet connectivity from the Remote Laptop using the telnet client.
* From the enable mode- take a screenshot(s) showing the updated running config with the appropriate changes. Use the "show run "command. Short for show running-config
```
show run
```
* Submission
  * Screenshot of successful ping (2 Points)
  * Screenshot of running config with all changes (8 Points)