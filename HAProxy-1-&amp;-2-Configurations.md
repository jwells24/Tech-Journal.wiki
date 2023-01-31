# HAProxy Server Configurations

* For project 2, we are going to be setting up two different ubuntu servers that will be running HAProxy and keepalived between each other.

### Configurations for internet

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

### Configuring HAProxy


### Configuring Keepalived
