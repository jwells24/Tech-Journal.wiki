# Creating the Xubuntu VM & Routing it through our network

* In this entry, we will be creating a new VM in our vcenter environment as well as setting it up to route through our network and to the internet. 

### Configuring the VM & Network

* Create the VM with 3 GB of RAM and 30 GB Storage using the tutorial created for creating VMs in vsphere from the fw tech journal entry. With the VM created and an ISO of xubuntu loaded, complete a minimal installation of xubuntu for your box.  

1. Run the script given in order to get the VM ready for cloning. Acquire the script using wget and the link to the script like below, then change the permissions of the script with the second command. Lastly, run the script with the third command. Also, when the script is complete, make sure to change the CD drive in VM settings to **Host Device** rather than the datastore ISO. 

```bash
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh

chmod +x ubuntu-script.sh

./ubuntu-script.sh
```

2. Now that the box is setup, change the network adapter to the 480-WAN so we can configure routing.

3. Our next goal is to get the box connecting to the internet, so let's edit the wired connection on xubuntu-wan. We should get a final IPv4 settings GUI looking like this, and now we should be connected to the internet.

![image](https://user-images.githubusercontent.com/70913875/215880518-f6ef1f8c-44a8-4404-ac25-f5418969bab3.png)

4. Next, change the hostname with the command below.
```bash
sudo hostnamectl set-hostname xubuntu-wan17
```


