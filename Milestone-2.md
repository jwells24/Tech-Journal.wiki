# Milestone 2
***
### Configuring MGMT01 

* First, we need to configure MGMT01 so that we have a GUI controller for our network **|** Log in to MGMT01 which is running Windows Server 2019,
and open the server manager **|** Change the hostname, set an IP, and fix the time zone for your server in server manager **|** Join the domain in server manager **|** In add roles & features, add the following roles under _Role Administration Tools_: _AD DS & AD LDS Tools, DHCP Server Tools, DNS Server Tools, File Services Tools_ **|** Now, add your domain controllers and other necessary servers to the server manager pool **|** From here, you can manage all of your servers from mgmt01

***
### Ansible/MGMT02

* On MGMT02, update your Ubuntu machine with _sudo apt-get update_  after configuring your network with netplan to use your DHCP server **|** Using the command _sudo apt install_ , install the following packages: _python3, python3-pip, tree_ **|** Install paramiko with _pip3 install paramiko_ **|** Continue using _sudo apt install_ to install _software-properies-common_ **|** Use the command  _sudo apt-add-repository --yes --update ppa:ansible/ansible_ and then install ansible with _sudo apt install ansible_ **|** Make a directory called Ansible and a sub-folder of your choosing. Add the following files into your sub-folder with _touch_: ansible.cfg, hosts, and playbookname.yml **|** Next, edit your hosts file and add your hosts with the convention _[groupname]_ and on the next line put the host IP. **|** Now, we can configure our playbook to do whatever tasks we want our ansible to do. In this case, I configured a playbook to add a configuration for DHCP to the dhcpd.conf file **|** Once the playbook is complete, we run _ansible-playbook --limit groupname playbookname_ and the playbook runs **|**

***
### Util

* I am going to add Util, which is a CentOS7 Server, to our domain hasan.local using RealmD **|** First, establish an internet connection to the DHCP server or assign a static IP  **|** Once you have internet, run the following command to install realmd and other packages needed: _yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y_ **|** Next, run the command _realm join --user=domainadmin jack.local_ and enter the password of the domain admin **|** Verify in your AD server that the computer has joined the domain, and your are finished 
***
### Redundant DHCP

* I will be working on a CentOS7 VM, as root user **|** Install DHCP with _yum install dhcp_ **|** Copy the example config file from _/usr/share/doc/dhcp*/dhcpd.conf.example_ to 
_/etc/dhcp/dhcpd.conf_ **|** Configure the DHCP config file by filling out the following parameters: _subnet, netmask, range, option subnet-mask, option routers, option domain-name-servers_ **|** Save the config file, then add the DHCP service to the firewall using _firewall-cmd --permanent --add-service=dhcp_ & _firewall-cmd --reload_ **|** Enable DHCP using _systemctl enable dhcp_ **|** Start the dhcpd service using _systemctl start dhcpd_ **|** Once these steps are complete, follow the exact same process on your second DHCP server **|** Once two servers are set up with DHCP, you are complete with redundant DHCP