### Week 1

Number systems are used to represent how information is processed in a computer. The binary number system uses only the digits 1 and 0 to represent information. The binary number system is the "Base 2" system, meaning that a digit can never reach the value of 2. The number must be built upon from the left instead of becoming 2. It is similar to the decimal system in that when a number reaches a value higher than 9, the digit to the left increases by 1 and the digit on the right is reset to 0. To convert binary notation to decimal notation, raise 2 to the nth power where n equals the number of bits in the word. Then subtract 1. A computer word is a set of information that a computer can process at one time. Computer words can reach up to 64 bits, so it can be bothersome to write every piece of data in binary. While it may seem easier to convert binary to decimal, there is actually a better number system to convert binary to and that is hexadecimal. Binary is often shown as groups of 4 bits. The decimal system is the "Base 10" system, and 10 is not divisible by 4, so we have a number system with a base divisible by 4. The hexadecimal system takes those groups of 4 bits and turns it into a single character. For example, 1111 in binary would be simply shown as the letter F in hexadecimal notation. The hexadecimal system uses digits 0-9 and letters A-F. "A" in decimal notation is 10, "B"  is 11, "C" is 12, and so on. The same rules apply for the decimal system that apply for the other two systems in that the number 0 is considered significant. If 0 is all the way to the left of a number, it has no value. If 0 is to the right of a digit, it means that digit is more than one place from the next digit. For example, 014 equals 14, but 104 does not equal 14. In binary, another example would be 0011 equals 0000 0011, but 1000 0010 does not equal 0011. Negative values also exist in these number systems and they use something called "two's complement encoding". When the very first bit in a word is 1, also known as the most significant bit, this denotes a negative number.

### Week 2 (A+ Textbook)

* Processor Overview
  * Central Processing Unit (CPU)
  * Executes instructions, performs calculations, and coordinates input/output operations
  * Motherboard and CPU are built with certain specs and depend on each other to work efficiently
* Processor Basics
  * Basics
    * Speeds measured in gigahertz (GHz)
    * Processors used to be only able to process 16 bits of information at a time, but now they can process 64 or 128 bits at one time
  * Buses
    * Electronic lines that send information through 1’s and 0’s
    * Lines that send data within the CPU are known as the internal data bus
    * 1 line per bit in internal data bus
    * External data bus is path between CPU and other devices
  * Pipeline
    * Processors have multiple internal data buses (pipelines) to make processing go faster
    * Pipelines allow for multi-tasking
* Cache
  * Registers temporarily hold calculations, data, or instructions
  * Instructions that CPU needs to follow is either in cache, MOBO memory, or hard drive
  * Cache provides fast access to certain information in memory to keep data moving efficiently
  * Performance depends on efficiency of cache controller
* Clocking
  * Clock speed illustrated as sine wave
  * Measures speed of transmission of 1’s and 0’s to and from CPU
  * Measured in GHz
* Graphics Processing Unit (GPU)
  * Prevents bottlenecking in CPU by processing video-related data
  * Contain hundreds of small cores
* Processor Cooling
  * Fans blow hot air from CPU out the back of the case
  * Heat sinks and liquid cooling both include absorbing heat through conduction and then releasing it out the back of the case
* Chipsets
  * MOBO chips that work with CPU
  * Holds information about the MOBO’s capabilities and features
  * Coordinates traffic to and from CPU and MOBO
  * South bridge controls features and interfaces on MOBO
* Guided Questions
  * Pipelining seems to have many advantages, but one disadvantage may be that it can split up tasks too much. There may be more direct approaches to certain tasks that may become more complicated if more pipelines are open at the same time. Pipelining may not be effective if a computer is only used for small tasks. The calculator app requires less information to be sent than playing a video game. If someone only uses their PC as a calculator and word processor, there is almost no risk of bottlenecking, making pipelining not as effective.
  * I use my personal computer mostly for schoolwork, but I do play video games on it occasionally. Because I play games that are more intensive on the CPU, an increase in RAM and cache would be more beneficial than more hard drive space. 


### Week 3

### Week 4

### Week 5

### Week 6 (A+ Textbook)

* Computer Management Console
* Managing Services And Applications
* Overview of the Windows Boot Process
* Recovery Console
* Advanced Boot Options/Startup Settings Menu
* System Configuration Utility
* Task Manager
* Guided Questions

### Week 8

* Difference Between Serial and Parallel Transmission
* Data Transmission – Parallel vs Serial
* Guided Questions

### Week 9 (A+ Textbook)

* Networking Overview
  * A network is two or more computers that are able to communicate with each other
  * Can be wired or wireless
  * Networks are typically categorized by size
    * Personal Area Network - A connection directly between two devices (i.e. Bluetooth device to PC); smallest size
    * Local Area Network - A group of devices connected to each other (i.e. several workstations at a company office)
    * Metropolitan Area Network - Multiple LANs within the same city. Ethernet networks are connected to each other wirelessly or with fiber (i.e. Brimfield Safety Complex, Town Hall, and Town Annex are all connected)
    * Wide Area Network - Network over a larger geographical area (i.e. Cellular service is provided by connecting to one huge network); largest size
* Network Topologies
  * Bus - Computers are connected to a single line and there are two distinct endpoints. Data goes through each machine in the path to see if the computer address matches the destination address.
  * Ring - Computers are connected in a ring. Similar to bus, but there are no endpoints.
  * Star - One central device, like a switch, has several lines going out to connect several computers. Switch ports have their own collision domains while a hub makes collisions more likely
  * Mesh - Similar to star, but computers are also connected directly to each other. Usually used for fault tolerance. If one line goes out, another line is available. 
* The OSI Model
  * Shows the path that data is transmitted through and how it is used
  * Please Do Not Throw Sausage Pizza Away
  * Please Do Not Tease Sexy Pamela Anderson (my teacher said never to use this one...shhhhhhh)
  * Layers
    * Application - Data - Data is used to do something. Gives software network capabilities. Firewalls operate at this layer
    * Presentation - Data - Translator. Presents data from one place in a format the new place will understand.
    * Session - Data - Establishing a synchronous connection and communication is working properly
    * Transport - Segments - Reliability and error detection/correction. Has protocols to determine how data is sent (hence Transport layer) 
    * Network - Packets - Frames turned to packets. Routers are network layer. Uses IP addresses. Sends data to networks rather than individual devices.
    * Data Link - Frames - Bits are chunked into frames. Switches operate at Layer 2. Uses MAC addresses.
    * Physical - Bits - Includes data media (cables), connectors, voltage levels, etc.
* The TCP/IP Model
  * Armadillos Take In New Ants
  * Layers
    * Application - Layers 5, 6, 7. Protocols include HTTP (80), HTTPS (443), POP, SMTP (25), IMAP, DNS (53), Telnet (23), FTP (20-21), TFTP (69), SNMP (161-162), and more
    * Transport - TCP and UDP, adds port numbers to headers so that the data knows where to go after it has reached the destination network address.
    * Internet - IP Addresses
    * Network Access - Preps data to be transported. Involves layers 1, 2, and 3 of OSI Model. Puts proper headers on packets to ensure a successful transmission. Determines media, creates unique source and destination MAC Addresses, etc.
* Network Addressing
  * 
* More IPv4 Addressing
  * 
* Network Troubleshooting
  * 
* Guided Questions
  * 
