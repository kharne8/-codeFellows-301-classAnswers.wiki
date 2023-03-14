## [What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)
***
1. What is a port?
- A port is a communication endpoint that allows data to be transmitted between devices over a network. Ports are assigned numerical values and are used to identify specific applications or services running on a device.

2. What does a port scanner send to a port to check the current status?
- Port scanners typically send a sequence of packets to a range of network ports on a target device or network. The scanner then analyzes the response it receives from each port to determine whether the port is open or closed.

3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.
- Open: If the target port is open it indicates that the port can be used to establish a connection with the device.
- Closed:  If the target port is closed the device is not listening for connections on that port and it cannot be used for communication.
- Filtered: If the target port is filtered, the device is using a firewall or other network security measures to block the scanner's requests and prevent unauthorized access.

4. What is the difference between TCP and UDP?
- Both are transport layer protocols used for communication between devices over a network, TCP guarantees reliable data transmission and error-checking while UDP is a connectionless protocol that does not guarantee reliable data transmission but provides faster data transfer.

## [Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)
***
List and describe the ports used for the following:
1. **Telnet** - Port 23 for remote terminal access and management of network devices.
2. **SSH** - Port 22 for secure remote access to network devices.
3. **DNS** - Port 53 for translating human-readable domain names into IP addresses that computers can understand.
4. **SMTP** - Port 25 for sending and receiving email messages.
5. **HTTP** - Port 80 for transmitting and receiving web pages and other data on the web.
6. **HTTPS** - Port 443 is a secure version of HTTP that uses encryption to protect the confidentiality and integrity of data transmitted over the internet.
7. **RDP** - Port 3389 for remote access to a desktop or computer system.
8. **Ping** - No specific port (uses ICMP echo request and reply packets) it is autility used to test network connectivity between devices.