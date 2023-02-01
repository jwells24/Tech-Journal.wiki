# Installing & Configuring Vcenter and a Datacenter

* In this wiki, we will be installing and configuring Vcenter in our environment.

### Installing Vcenter

1. The first thing we want to do, on our xubuntu-wan box, is to point the CD/DVD drive to a datastore ISO file, the VCSA 8.0 ISO. 

![image](https://user-images.githubusercontent.com/70913875/216077227-fb4a99a1-2e04-4ce6-a9e0-1cf5e29d0506.png)

2. Next, we want to make sure the drive is mounted, and access the directory at **/media/jwells/'VMware VCSA'/vcsa-ui-installer/lin64**. In this directory, use the command below to start the installation.
```bash
./installer
```
3. Choose Install at the page below.

![image](https://user-images.githubusercontent.com/70913875/216078142-b85cf8c7-e886-41b6-ba65-5a0dfa65cc51.png)

4. Set the Correct IP address at the page below, root username, and password to setup a connection to your ESXi box. 

![image](https://user-images.githubusercontent.com/70913875/216078464-54443e3c-1ebd-445f-a2b3-0dabddab0401.png)

5. Set a VM Name and password, then leave deployment size at default.

6. At select datastore, select the larger of the two datastores and make sure thin disk mode is enabled.

![image](https://user-images.githubusercontent.com/70913875/216080019-548646fa-4b82-48a5-beca-7a1290726641.png)

7. At the network settings page, ensure you set the correct IP address, gateway, and DNS server as shown below.

![image](https://user-images.githubusercontent.com/70913875/216080459-4b6d7baa-8a88-497d-9f00-6cb6548444d3.png)

8. Once the Stage 1 installation is finished, hit continue and login to your root account. 

9. Starting with the stage 2 installation, in Vcenter Server Config use these NTP time protocols shown below. 

![image](https://user-images.githubusercontent.com/70913875/216084017-85fcc5ad-b369-4f6b-bf52-c755b59ec3e5.png)

10. 




