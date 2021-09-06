# Notes on SNMP

* SNMP: Simple Network Management Protocol is used to monitor computers on a network.

* SNMP uses the command snmpwalk to return data about a system and its network activity when ran from a network monitor server. Ex. snmpwalk -Os -c SYS265 -v2c web01-jack system

* SNMP must be allowed through the firewall along with UDP, and it must be enabled and activated. It also must be installed on the network monitor as well as the host system.

* SNMP services can also be enabled via server manager on windows. The SNMP feature can be installed on to any server managed in server manager. 