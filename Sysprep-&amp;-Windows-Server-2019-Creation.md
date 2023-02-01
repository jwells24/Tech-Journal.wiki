# Sysprepping Windows Server 2019

* For this wiki, we will be creating a new Windows Server 2019 box and prepping it for use with AD & DHCP. First off, refer to the [this entry](https://github.com/jwells24/Tech-Journal/wiki/Adding-ISO%27s-%26amp%3B-Networking) to pull down the Windows Server 2019 VM to the ISOs datastore so we can create the new VM.

### Creating the VM

1. First, we need to navigate to "Create a new Virtual Machine" in ESXi and create a new virtual Machine. Make sure to use thin-provisioning, and use the Windows Server 2019 ISO. We will also be using ESXI 8.0, with default RAM and storage options. 

![image](https://user-images.githubusercontent.com/70913875/216069140-d7993bd7-9092-4082-bfb6-2a7335ec3211.png)

2. Navigate through the Windows Server boot setup, using the default options except for a few places. When selecting the OS, choose "Desktop Experience" like down below. Also, make sure to select "Custom Install" and select the only drive available. 

![image](https://user-images.githubusercontent.com/70913875/216069803-e5be3aca-f91f-48c0-9711-797e4dfe2fd4.png)


3. Once you reach the "Set Password" screen, enter audit mode by pressing **CTR + Left Shift + F3**. Now, you should be here.

![image](https://user-images.githubusercontent.com/70913875/216071888-ae9737db-9cbb-4103-97bc-1ca9c51b3d12.png)

4. Now, run powershell as an administrator and type the command below, sconfig, to enter configuration.
```bash
sconfig
```

5. First, in sconfig, change the Windows Update Settings to manual by choosing "Windows Update Settings" and selecting Manual.

6. Next, in sconfig, change the time zone to Eastern time so the time and date are correct.

7. Next, Search for All updates to your box and download/install all of the updates. 

