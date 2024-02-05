* Sources:
  * 
* You will not always have tools on target, so a few other methods using native commands will also be introduced.
* Try the following
  * Open up wireshark with a display filter on tcp port 80
  * Execute `bash -c "echo >/dev/tcp/10.0.5.21/80"`
    * `bash` - Use /bin/bash shell
    * `-c <string>` - Take a string as an option as run it as a command using /bin/bash
    * `"echo >/dev/tcp/10.0.5.21/80"` - /dev/tcp is a special file that allows you to establish network connections using the TCP/IP protocol. It provides a simple way to communicate with remote servers over a network. Using /dev/tcp, you can open a network socket and read from or write to it, similar to how you would read from or write to a file.
  * Capture the TCP handshake, push and then tear down.

Deliverable 1.  Provide a screenshot. Make sure to take a look at the interplay of TCP flags during setup and teardown of the tcp connection.

Hint: If your device is having too much unrelated communication in the network, you can filter the IP address to the one we are establishing communication with.

 

With bash - single host single port

Let's extend the example above by

    Creating a list of targets (you can use sweep.txt should you wish) shown in 1.
    Create a short  list of popular tcp ports (exhaustive scans do take time)
    Recreate the script shown in 3.  Collaborate with your teammates and add enhancements such as error checking, parameter and option checking and output enhancement (in its current state it provides csv output).  Make sure to give credits in your code with a few comments.

image.png

Deliverable 2.  Execute your script (demo your enhancements as well), provide a source code listing (also upload this to your technical journal).  Capture a screenshot of your program run similar to the one below. (Note, the ports may be different at the time of this lab).

image.png

Deliverable 3.  So, you notice we target the file /dev/tcp/thehostip/thetcpport. Can you find this file in kali? Break out our friend google and see if you can find out what is going on. Briefly explain what you discover.

 

NMAP

Nmap default scan:
Begin a new wireshark session.  Run a default scan against 10.0.5.31

-> sudo nmap 10.0.5.31

Deliverable 4.  Provide a screenshot showing your nmap output

You will notice right away that the default nmap scan begins by an ICMP echo request, a SYN to 80 and 443 and an ICMP timestamp request.  It then SYN scans 1000 popular ports.  To see how it behaves against a given port, find one reported to be open (different from the example and observe the TCP FLAGS being invoked by client and server.  The following image shows the server responding with a SYN/ACK (meaning the port is open) similar to the one below.

image.png

Hint (Again): If your device is having too much unrelated communication in the network, you can filter the IP address to the one we are establishing communication with.

Deliverable 5. find another open port, create the appropriate display filter and submit a screenshot similar to the example (but with another port).

 

Nmap single port:
Restart a new wireshark capture and clear any display filters.  Run the following command:

-> sudo nmap 10.0.5.31 -p 3389

    Look for traffic to and from port 3389.  Anything else is part of the default host discovery process.
    Run the same command without sudo

Deliverable 6.  Describe the difference in the two wireshark captures

 

Limiting NMAP's host discovery with -Pn

Deliverable 7.  Add the -Pn flag and provide a wireshark display.  You should have a total of 3 packets and evidence of a simple SYN scan similar to the one below.

image.png

Deliverable 8. Provide links to any source code written in accomplishing this lab's objectives (remember, you can collaborate with your teammates on this).  If you were asked to write a script (more than a line), make sure this is an actual file uploaded to the source part of github as opposed to a wiki entry (though you can certainly link to this file in your wiki).