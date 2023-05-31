# What is a port? Describe it with an analogy that would help a family member understand.
A computer that can use a physical network connection to handle many incoming and outgoing requests by assigning a port number to each.
A port is like multiple doors in a house. Each door has its own label showing what it is used for. 
# What does a port scanner send to a port to check the current status?
A port scanner sends a series of packages (probe packets) to a specific port on a target device to check the status.
# When a port scanner sends a request to connect, what are the three possible responses? Describe them:
* Open- The target device acknowledges the connection request and is ready to establish a connection. 
* Closed- The target device received the connection request but is responding by saying that the port is not open for communication. 
* Filtered- The target device did not respond to the connection request meaning the firewall or another filtering mechanism is in place preventing the scanner from receiving a response. The filtered port does not say if it is open or closed. 
# What is the difference between TCP and UDP?
TCP offers reliable and ordered data delivery with additional overhead. UDP offers fast but unreliable transmission with no guarantees.
# List and describe the ports used for the following:
* Telnet- (Port 23 TCP)- Allows remote access and control of devices over a network. Port 23=Telnet communication
* SSH- (Port 22 TCP)- Provides encrypted communication and secure authentication. Port 22=Default for SSH
* DNS- (Port 53 UDP/TCP)- Translates domain names into IP addresses. It facilitates the mapping of domain names to corresponding IP addresses. Port 53=DNS queries and responses. 
* SMTP- (Port 25 TCP)- Protocol for sending email messages between servers. Port 25=default for SMTP communication
* HTTP- (Port 80 TCP)- Protocol used for transmitting and accessing web pages and other resources on the internet. Port 80=default for unencrypted HTTP traffic
* HTTPS- (Port 443 TCP)- Secure version of HTTP. Port 443=default for encrypted HTTPS traffic
* RDP- (Port 3389 TCP/UDP)- Protocol used for Remote Desktop connection. Port 3389=default for Remote Desktop communications. 
* Ping- (ICMP echo request)- No specific port. Used to test the reachability and response time of a network device or host. 
# Citation:
* https://www.varonis.com/blog/port-scanning-techniques
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/