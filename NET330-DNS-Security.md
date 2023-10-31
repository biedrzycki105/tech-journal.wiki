### DNS Security
* Recursive vs Iterative DNS Queries
  * Recursive Queries
    * In a recursive lookup, a client will request the IP address of a given domain from their local DNS server. That server will either have an answer, or it won’t. Recursive queries go from one server to another until an answer is received or the query is dropped. 
  * Iterative Queries
    * In an iterative lookup, a client will request the IP address of a given domain from their DNS server. If the requested domain name (sales.erik.com) is not locally stored on the local DNS server, it will query the root DNS server. The root DNS server has records of TLD servers and will then tell the local DNS server to query the TLD server (.com). The TLD server then tells the local DNS server to query the correct Authoritative DNS server (.erik.com).

  * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/90d057e6-7918-4496-8142-073ff89fe84c)

* DNS Security
  * What type of attack can occur as a result of enabling DNS recursion on a DNS server?
    * A DNS cache poisoning attack can occur. A DNS cache poisoning attack is a type of man-in-the-middle attack where DNS queries are intercepted and responded to with false information. That way, when a query returns to the client with a response, incorrect information is saved to that client’s cache as well as the local DNS Server’s cache. Until that cache is cleared, it will continue to direct clients to illegitimate or malicious websites. With recursive DNS, there is no way to see what happens to the query after it leaves the local network. With iterative DNS, since the local server always gets a response with the address to either another DNS server or the intended destination. The local server makes all the queries so all traffic passes through there. 
    * DNS amplification is another type of attack. DNS amplification is a type of DDoS attack that uses a botnet to flood a server with DNS queries. A DNS server that accepts recursive queries is needed to carry out this kind of attack, because the amplified DNS packets are responses to recursive DNS queries.
  * Describe in a few sentences how recursion should be configured on an organization's DNS server.
    * Recursion should rarely be used. An organization should not use recursion for any external services, but it can prove to be useful and very efficient for local services. Any queries for locally hosted servers will be resolved quicker with recursive DNS than with iterative DNS. With recursion, if a query cannot be resolved, the request will be dropped. With iterative DNS, the local server will reach out and try to get an answer before saying it cannot be resolved.
* DNS Views
  * DNS Views allow a name server to provide a different amount of information based on who is accessing it. When DNS receives a DNS request, the request is processed to associate it with a DNS view. The client source and/or destination address is matched to the source and destination Access Control Lists configured on the view. Once a request is matched to a DNS View, only the data in that view is available to the request.
* IP Address Management
  * IPAM manages and tracks the used and unused addresses in a given IP address space. IPAM allows for more visibility of the network. It allows for more strict monitoring and makes it easier to detect anomalies. By automating IPAM or using software, it allows for IPAM to be done dynamically as devices leave and join the network. By having an IP inventory that does not need to be manually updated, it allows for NOCs and SOCs to operate more efficiently 
