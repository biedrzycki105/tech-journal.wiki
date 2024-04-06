## Summary
## Activity
### Deliverable 1
* ```
  #!/bin/bash
  
  network=$1
  port=$2
  
  echo "host,port"
  for ip in $(seq 1 254); do
     ipaddr="$1.$ip"
     timeout .1 bash -c "echo >/dev/tcp/$ipaddr/$port" 2>/dev/null && echo "$ipaddr,$port"
  done
  ```
### Deliverable 2
* Provide a screenshot similar to the one below that shows your directory structure and the source code of your /24 port scanner.  Note, this code can be 1 liner, but I want you to go through the process of submitting source code to github.

#### DNS Reverse Lookup

* Go ahead and ignore 10.0.5.2 (the firewall if it shows up in your scan) and settle in on the one other DNS server (10.0.5.22) that you've found.  We are going to attempt a zone transfer. This won't work because it is a secured DNS server.

* Now, let's try a reverse lookup.  Take a look at the following nslookup command.  We can force nslookup to use a specific dns server (2) to lookup a host (1)
### Deliverable 3
* Write a script that takes a network prefix and a specific dns server in which to perform a lookup. Assume a /24 network. Provide a screenshot similar to the one below showing the program run.
  * ```
    #!/bin/bash
    
    network=$1
    dnsServer=$2

    echo "dns resolution for $network"
    for ip in $(seq 1 254); do
       ipAddr="$1.$ip"
       nslookup $ipAddr $dnsServer | grep name
    done
    ```
### Deliverable 4
* Provide a screenshot similar to the one below that shows your directory structure and the source code of your dns resolver.
#### Using NMAP
### Deliverable 5 
* Use nmap to find your DNS servers.  Figure out how to:
  * skip host discovery
  * use a grepable output to send results to dns-servers2.txt
  * only scan for a single tcp port across 10.0.5.0/24
  * only report "open" ports
  * see if you can use a bash 1 or 2 liner to list the unique IP addresses that respond to DNS lookups.
* Provide a screenshot similar to the one below that shows the nmap run and output as well as the parsing of dns-servers2.txt

#### Reverse Lookup with NMAP
### Deliverable 6
* The following nmap command will use -sL (list targets) while specifying a dns server. See if you can do some magic with grep and cut or awk to produce output similar to the one below. Provide a screenshot showing your modified nmap run. Note, you may have different hosts listed as our target environment changes and grows over time.

#### Zone Transfer

* Refer to the following site: https://digi.ninja/projects/zonetransferme.php
* This security researcher has kindly set up a weak dns server that allows zone transfer.  We will use the following commands to see what a successful zone transfer looks like.
* Find the name servers:
* Note, in some of the later versions of Kali, you need to hunt down the name servers within very verbose output. 
* Attempt the zone transfer:

* Some parsing of zt.txt:

### Deliverable 7 
* zt.txt should have some useful information, see what you can do to parse it in a manner that we have a hostname and associated ip address. Provide a screenshot similar to the one below. Note, the screenshot below is not quite perfect as not every host has an IP address.

### Deliverable 8
* You've already uploaded source code, make sure that you create a page on dns enumeration and link to your uploaded shell scripts and also create content on the other interactive commands you used in this lab. Provide a link to this content page.

### Deliverable 9
* Your chronological reflection should capture what you learned and wrote during this activity (you can link to things like your source code and your technical articles). Provide a link to your reflection entry.