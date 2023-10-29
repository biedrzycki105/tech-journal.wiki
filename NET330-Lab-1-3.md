Header Field | Description | Hexidecimal Value | DecimalValue/Text
-- | -- | -- | --
The IP protocol version number | Version 4 or 6 |   |  
The 4-bit header length | Specifies the number of 32-bit words in the header. |   |  
8-bit type of service | As an example, voice over IP in order to prioritize traffic. |   |  
The datagram length in the number of bytes | Includes header and data and comprises the remaining 16 bits. |   |  
The ID and Flag fields | Used to identify and control fragments. |   |  
The fragment offset | Used for fragmentation/reassembly. |   |  
The time to live | The allowed maximum number of remaining hops, decremented at each router. |   |  
The upper layer protocol | Used in the payload of the IP datagram, e.g., TCP has a value of 6 as shown in Table 10.6
The header checksum | Performs error checking on the header. |   |  
Source IP Address |   |   |  
Destination IP Address |   |   |  
The options | Follows the source and destination addresses  . The options can be used for source route, i.e., specifying the IP  address of each hop, and route record, i.e., recording the IP address of  each hop. They are rarely used for security reasons.