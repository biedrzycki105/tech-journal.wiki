## Summary
## Activity
### Deliverable 1
* ```
  #!/bin/bash
  
  network=$1
  port=$2
  
  echo "host,port"
  for ((ip=1; ip<=254; ip++)); do
     ipaddr="$1.$ip"
     timeout .1 bash -c "echo >/dev/tcp/$ipaddr/$port" 2>/dev/null && echo "$ipaddr,$port"
  done
  ```
### Deliverable 2
### Deliverable 3
* Write a script that takes a network prefix and a specific dns server in which to perform a lookup. Assume a /24 network. Provide a screenshot similar to the one below showing the program run.
  * ```
    #!/bin/bash
    
    network=$1
    name_serv=$2

    echo "dns resolution for $network"
    for ((ip=1; ip<=254; ip++)); do
       ipaddr="$1.$ip"
       nslookup $ipaddr $name_serv | grep name
    done
    ```