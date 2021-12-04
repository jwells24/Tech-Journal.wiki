# Milestone 2
***
### Ansible/MGMT02

* 

***
### Util

* 
***
### Redundant DHCP

* Install DHCP with _yum install dhcp_ **|** Copy the example config file from _/usr/share/doc/dhcp*/dhcpd.conf.example_ to 
_/etc/dhcp/dhcpd.conf_ **|** Configure the DHCP config file by filling out the following parameters: _subnet, netmask, range, option subnet-mask, option routers, option domain-name-servers_ **|** Save the config file, then add the DHCP service to the firewall using _firewall-cmd --permanent --add-service=dhcp_ & _firewall-cmd --reload_ **|** Enable DHCP using _systemctl enable dhcp_ **|** Start the dhcpd service using _systemctl start dhcpd **|** Once these steps are complete, you can configure your local devices to use DHCP and interact with your DHCP server