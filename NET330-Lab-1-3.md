Header Field | Description | Hexidecimal Value | DecimalValue/Text
-- | -- | -- | --
The IP protocol version number | Version 4 or 6 |   | 4 |
The 4-bit header length | Specifies the number of 32-bit words in the header. |   | 20 bytes | 
8-bit type of service | As an example, voice over IP in order to prioritize traffic. | 0x00 | DSCP: CS0, ECN: Not-ECT |
The datagram length in the number of bytes | Includes header and data and comprises the remaining 16 bits. |   | 187 bytes | 
The ID and Flag fields | Used to identify and control fragments. | ID: 0x0f187 Flags: 0x0 | ID: 61831 Flags: 0 |
The fragment offset | Used for fragmentation/reassembly. | 0 | 0 | 
The time to live | The allowed maximum number of remaining hops, decremented at each router. |   | 128 |
The upper layer protocol | Used in the payload of the IP datagram, e.g., TCP has a value of 6 as shown in Table 10.6
The header checksum | Performs error checking on the header. | 0xbfcc | Validation Disabled |  
Source IP Address | | | 192.168.3.100 |  
Destination IP Address | | | 192.168.3.255 |   
The options | Follows the source and destination addresses  . The options can be used for source route, i.e., specifying the IP  address of each hop, and route record, i.e., recording the IP address of  each hop. They are rarely used for security reasons.

![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/c6693789-9da0-45f1-8097-01278ca851ca)
