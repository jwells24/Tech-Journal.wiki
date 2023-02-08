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

9. Starting with the stage 2 installation, in Vcenter Server Config, some of the data should automatically appear. Make sure to make the config page look like the image below by changing the time synchronization name and the hostname if they are not correct.

![image](https://user-images.githubusercontent.com/70913875/217390750-c4c85b14-9430-4d7e-80d6-6b154e6a507b.png)

10. In the SSO configuration on the next page, change the single sign-on domain name to vsphere.local and input a password for the admin.

![image](https://user-images.githubusercontent.com/70913875/217391217-c30062aa-af6a-423d-9f83-d49a7dc83e41.png)

11. Uncheck the box for CEIP, and finish with the Stage 2 installation.

12. Once the stage two installation has finished, our next step is to navigate to **http://vcenter.jack.local** and log in as **administrator@vsphere.local**. Our Vcenter box has been successfully created and deployed.

### Creating a datacenter and adding Hosts

1. In the vcenter UI, right click on **vcenter.jack.local** and click on **New Datacenter** and name it appropriately.

![image](https://user-images.githubusercontent.com/70913875/217394749-7c75a57a-c5e6-421b-aa6a-d6656548fe11.png)

2. Next, let's add a host by right clicking on our new datacenter and clicking **Add Host**

![image](https://user-images.githubusercontent.com/70913875/217394853-5d57ae4b-d391-4fb3-bea1-bfe9109e02b3.png)

3. Let's add our ESXi host. Use the IP address **192.168.7.17** and input the username **root** and the correct password. With a successful connection, we should see this information pop up in the next step. 

![image](https://user-images.githubusercontent.com/70913875/217395197-0bd7d68d-84ac-4e9a-b24d-5c92bbff6d75.png)

4. Assign the evaluation license to our vm and move through the defaults for the rest of the configuration. Now, our host should appear in the folder **480-Devops**. 







