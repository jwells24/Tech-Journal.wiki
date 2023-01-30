# Web01 Configuration

1. The first task for us, after resetting the password to web01, is to change the hostname of the box with the command below. 
```bash
hostname web01
```
2. We don't need to change any password because we just reset our root password to get in, so lets acquire connectivity.
```bash
nmtui
```
* Setting up the network through the GUI, using nmtui, we should end up with network settings like this. 
![image](https://user-images.githubusercontent.com/70913875/215565645-c0c83149-3978-4b91-b52b-b8ae26f966bb.png)

3. Disable Root SSH by editing the file below with the command below, and changing **PermitRootLogin yes** to **PermitRootLogin no**
```bash
sudo vi /etc/ssh/sshd_config
```
4. 
