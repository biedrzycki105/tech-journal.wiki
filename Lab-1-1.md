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

