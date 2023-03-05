# Availability & Redundancy Security Reflection

**1.** 
* Problem: Lack of dedicated DMZ Network

* Solution: Our WAN segment acts as a makeshift DMZ network for us, but I think we could improve our overall network structure to include a DMZ. A better network architecture in my eyes would be having connections from the internet first connect to our a WAN/DMZ router/firewall. In the DMZ would be boxes such as guest computers that cannot access the LAN or OPT networks. In our current configuration, accessing the xubuntu-wan box could lead enemies deeper into our networks. 

**2.** 
* Problem: Use of HTTP over HTTPS

* Solution: In an internet environment where we were having people actually connect to our web servers, it would improve security greatly to use HTTPS. This setup would not take too long either and we already have HAProxy servers ready to deal with the increased server load from HTTPS. 

**3.** 
* Problem: Lack of domains

* Solution: Implementing a domain and domain administrators to be used across our environment would greatly improve access control. Although we have a lot of linux machines which make domains harder, it would provide better access control if we had domain administrators with restricted access to different parts of our environment. This would allow us to restrict root access, such as ssh, across our boxes. With domain administrators designated to certain areas, losing one account would not result in a loss of the entire network. 