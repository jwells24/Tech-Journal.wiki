# Creating a Wireguard VPN

* In this tech journal entry, we will be installing wireguard and creating a VPN tunnel between our AWS instance and xubuntu-lan.

### Install Wireguard

1. Install wireguard using the commands below.
```bash
sudo apt-get update

sudo apt-get install wireguard
```

### Generate a key

1. CD into the /etc/wireguard directory. 