# HAProxy Server Configurations

* For project 2, we are going to be setting up two different ubuntu servers that will be running HAProxy and keepalived between each other.

### Configurations for internet **(Netplan)**

* Keep in mind, we are using ha1 and ha2 as two proxy servers, so these configurations will be used on both ha1 and ha2 with only minor differences in IP address. 

1. Log into the boxes and elevate to root, as well as change the password for champuser with the commands below.
```bash
sudo -i

passwd champuser
```

2. These are ubuntu servers, so we need to use netplan for initial internet access. Do this by editing the /etc/netplan/00-installer-config.yaml file and changing it so that it looks like the lines below. Also, indentation is very important. 
```bash
networks:
  ethernets:
    ens160:
      dhcp4: false
      addresses: [10.0.6.20/24]
      nameservers:
        addresses: [10.0.17.2]
      routes:
        - to: default
          via: 10.0.6.1
  version: 2
```

3.  Once you have the configuration file complete, use first command below to check if your file is set up correctly and the second command to apply the network changes. 
```bash
sudo netplan generate

sudo netplan apply
```

4. Change the hostname with the command below
```bash
hostname ha1
```

### Installing & Configuring HAProxy

* This process was done on both HAProxy servers. Also, this is the tutorial I followed to install HAProxy: https://linuxhostsupport.com/blog/how-to-install-and-configure-haproxy-on-ubuntu-20-04/

1. Install HAproxy with the commands below. Each line is a seperate command, to be done in successive order from the top.
```bash
sudo apt update && sudo apt upgrade

sudo apt show haproxy

sudo apt install software-properties-common

sudo add-apt-repository ppa:vbernat/haproxy-2.5

sudo apt update

sudo apt install haproxy
```

2. Now that HAProxy is installed, we need to configure it for our webservers. Edit the haproxy.cfg file at **/etc/haproxy/haproxy.cfg** and append these lines below. Make sure to use the correct addresses.
```bash
frontend haproxy-main
    bind *:80
    option forwardfor  
    default_backend apache_webservers    

backend apache_webservers
    balance roundrobin
    server web01	10.0.5.100:80 check
    server web02	10.0.5.101:80 check
```

3. Now, you're load balancer should be working correctly. Configure HAproxy the same way for ha2, and both load balancers will be working.

### Installing & Configuring Keepalived

* Keepalived should be installed the same way on both HAproxy servers. Tutorial I followed: https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/

1. Install keepalived with the command below.
```bash
sudo apt install keepalived
```

2. Edit the configuration file at **/etc/keepalived/keepalived.conf** and create the file below with the correct information. Make sure the interface and virtual IP address are set correctly. 
```bash
! Configuration File for keepalived

global_defs {
   notification_email {
     jack.wells@mymail.champlain.edu
   }
   smtp_server localhost
   smtp_connect_timeout 30
}

vrrp_instance VI_1 {
    state MASTER
    interface ens160
    virtual_router_id 101
    priority 101
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass 1111
    }
    virtual_ipaddress {
        10.0.6.19
    }
}
```

3. With this configuration file in place, restart keepalived and check the status with the commands below and it should be working.
```bash
sudo systemctl restart keepalived

sudo systemctl status keepalived
```
