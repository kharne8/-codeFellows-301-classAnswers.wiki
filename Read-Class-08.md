[Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)
---

1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
- Authentication is like proving your id to enter a private building, Authorization is like being given permission to enter specific rooms of the building, and Accounting is like tracking what you did inside the building.

2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
- If the ACS server fails to authenticate a user during AAA implementation, the administrator should verify the user's credentials and check the server's functionality. They may also need to investigate potential network or connectivity issues.

3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
- The NAS acts as a gateway between the user and the network, sending authentication requests to the ACS server and receiving authorization and accounting information in return. It is responsible for controlling access to the network and managing user sessions.

[RADIUS Concepts](https://wiki.freeradius.org/guide/Concepts)
---

1. What are the benefits of using RADIUS for authentication and authorization?
- RADIUS provides centralized authentication and authorization management, making it easier to manage user access and permissions. It also supports a variety of authentication methods and is commonly used in large networks with many users.

2. What is RADIUS and what does it stand for?
- RADIUS (Remote Authentication Dial-In User Service) is a protocol used for remote authentication and authorization. It provides a standardized way to manage user access across different network devices and services.

3. Research: What encryption algorithms does RADIUS use?
- RADIUS supports a variety of encryption algorithms, including MD5, SHA1, and EAP. The specific encryption algorithm used depends on the authentication method being used and the configuration of the RADIUS server and clients.

