## Summary
![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/5cbfabcd-1d3d-4013-b3ba-c26b238935db)
* Set up the topology above. Ensure that the laptop can ping the server.

## Step-by-step
* Power on router and console in. Make the following changes:
  * Enter global configuration mode
    ```
    conf t
    ```
  * Assign IP addresses to Fa0/0 and Fa0/1 and activate those interfaces
    ```
    int fa0/0
    ip addr 192.168.3.1 255.255.255.0
    no shutdown
    int fa0/1
    ip addr 192.168.1.1 255.255.255.0
    no shutdown
    ```
   * exit global config mode and save the running config to the startup config
      ```
      ^Z
      copy run start
      ```
* Change the IP of the laptop and the server 
  |Machine|IP|Mask|
  |---|---|---|
  |Laptop|192.168.3.100|/24|
  |Server|192.168.1.100|/24|
* Ping the server from the laptop
  * Click the closed envelope icon on the top of the screen. Then click the laptop. Then click the server. The below output shows a successful ping.
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/79402999-eafd-4ad1-b5b9-56b089593bf9)

