### Overview

* In this first lab, the primary objective is to create the routing and work on the beginning of our DMZ. This means we need to set up roadwarrior1, set up our firewall, set up our log server, and set up our web server. These systems use Ubuntu and Centos, and we need to set up networking and add users to all of these systems. 

* Once we have established networking, we need to work on allowing the DMZ to communicate with the firewall and establish routes between the firewall and systems in the DNS. We use VYOS to configure our router, and once we have all of our systems communicating properly, we set up rsyslog on log01 to be able to log web01. 