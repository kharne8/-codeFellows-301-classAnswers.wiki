[Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)
---

1. What is the main purpose for implementing NAT on a network?
- The main purpose of implementing Network Address Translation (NAT) is to enable multiple devices on a local network to share a single public IP address for communication with devices outside the local network while conserving public IP address space and providing an additional layer of security.

2. At what layer of the OSI model does NAT happen?
- It happens at Layer 3.

3. What happens to packets when NAT runs out of addresses in the pool of available IPs?
- When NAT runs out of available IP addresses in its pool, it can no longer assign unique public IP addresses to new devices, resulting in dropped or denied connection requests.

4. What disadvantage does using NAT pose for routers?
- One disadvantage of using NAT for routers is that it introduces additional processing overhead, which can impact router performance and increase latency in network communication.