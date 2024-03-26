## Summary
## Lab
### Deliverable 1
* Make a script to nslookup every address in a /24 subnet on the given DNS server
  ```
  foreach($ip in 1..254){
    Resolve-DnsName -DnsOnly $1.$ip -Server $2 -ErrorAction Ignore
  }
  ```
  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/0b411500-4a86-42d7-b6ef-a6a80f502cea)
 