# Creating the Xubuntu VM & Routing it through our network

* In this entry, we will be creating a new VM in our vcenter environment as well as setting it up to route through our network and to the internet. 

### Configuring the VM & Network

* Create the VM with 3 GB of RAM and 30 GB Storage using the tutorial created for creating VMs in vsphere from the fw tech journal entry. With the VM created and an ISO of xubuntu loaded, complete a minimal installation of xubuntu for your box.  

1. Run the script given in order to get the VM ready for cloning. Acquire the script using wget and the link to the script like below, then change the permissions of the script with the second command. Lastly, run the script with the third command. 

```bash
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh

chmod +x ubuntu-script.sh

./ubuntu-script.sh
```