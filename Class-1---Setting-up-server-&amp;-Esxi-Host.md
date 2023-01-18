# Server & ESXi Installation

* Server Number 7

1. Plug in server and power on, ensure that server is connected to the network.

2. Navigate to the IP address of the server in the web browser, in this case 192.168.7.51.

3. At the login page, login to the server using the given credentials. 

* Now, you should see this page.

![image](https://user-images.githubusercontent.com/70913875/213212916-9b766cfa-0b6a-4feb-bd44-8259a067ad1a.png)

4. The next step is to access the server via IkVm in order to install ESXI from the USB stick. 

![image](https://user-images.githubusercontent.com/70913875/213213200-4e45955c-2816-437a-87b5-450717a3a7cc.png)

5. Reset the server, and hit F11 while the server is restarting to access the boot menu. 

![image](https://user-images.githubusercontent.com/70913875/213216849-0c35ff1b-ab23-401a-8f47-08146a17cc9d.png)

6. In the boot menu above, select the USB device, in this case it is **UEFI: General UDisk 5.0**

7. Now, you should be in the ESXi installer, and once the install is finished you will reach this screen.

![image](https://user-images.githubusercontent.com/70913875/213220685-411a9714-6d49-4664-848d-a3786efc196f.png)

8. Move through the prompts and select the proper storage as well as set the root password. 

![image](https://user-images.githubusercontent.com/70913875/213221350-5706bcee-4336-4c5f-8397-2998c35a79b1.png)

![image](https://user-images.githubusercontent.com/70913875/213221504-e036a682-7ddd-4715-8eee-4697f6bc6ec1.png)

9. Now, you will reboot the server and reach a page where the DHCP lookup is failed. Next, you have to set the Static IP, gateway, subnet mask, and DNS servers for the server. Once you have set the static IPs, plug in the cable into the first NIC slot on your server and change the NIC adapter to the one that says connected. 

10. Once you switch the network adapter to the correct one, you should be able to access ESXi from chrome and your server should be at this page. 

![image](https://user-images.githubusercontent.com/70913875/213230262-5ce31a77-b6e4-43dc-a2c2-bb22d3ab7af0.png)

11. Access your ESXi host from the browser, and disconnect the ethernet cable in the IPMI port and leave the ethernet cable in the NIC 1 slot. 

![image](https://user-images.githubusercontent.com/70913875/213236464-b3eb11cf-db8e-45a4-b41d-659b07e05e7e.png)

12. Now that ESXi is installed, the installation is complete.






