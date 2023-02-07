# Vyos01 & Vyos02 Documentation

* For this first project, we need to configure two VYOS routers on our network that will eventually work redundantly with each other. Below, for each router, are the steps in which I configured each of the routers and every command I used. Also linked below are the compiled VYOS configurations for each router. 

## Vyos01 & Vyos02

* For the purpose of this lab, I used the same commands on both of VYOS Routers, except for the small changes like different IP addresses as well as individual system information. The command outputs for both routers can be found below:

* Vyos01 - [Week2ConfigCommands](https://github.com/jwells24/Tech-Journal/blob/master/SEC-440/FirewallOutputs/vyos01-SEC440-project1.txt)
* Vyos02 - [Week2ConfigCommands](https://github.com/jwells24/Tech-Journal/blob/master/SEC-440/FirewallOutputs/vyos02-sec440-week2.txt) 

1. Set Host-Name

![image](https://user-images.githubusercontent.com/70913875/212953407-9291553a-83d9-484e-ac3f-c6c7b85aabe0.png)

2. Change default password for Vyos user, then add user and set a password for them. 

![image](https://user-images.githubusercontent.com/70913875/212959197-fa44fe78-7e27-4f83-9094-ab6f023ec8f6.png)

![image](https://user-images.githubusercontent.com/70913875/212959846-86c29017-85a9-4316-96ff-cd1aec9033f3.png)

![image](https://user-images.githubusercontent.com/70913875/212959960-4810ab19-e39c-4c01-a067-3dc610c2f790.png)

3. Set static route to gateway and add a name server

![image](https://user-images.githubusercontent.com/70913875/212960105-8d703d08-bc5f-4e0e-8065-80faa72ba735.png)

![image](https://user-images.githubusercontent.com/70913875/212960605-b12551c0-675e-43b3-b508-64e3127b6c2e.png)

4. Set eth0 to the WAN interface IP

![image](https://user-images.githubusercontent.com/70913875/212960372-9027f5f9-e0be-4aa4-82a1-6d7912e6bc1f.png)

![image](https://user-images.githubusercontent.com/70913875/212961652-1f4ea5d0-0a67-4163-bd2d-75f4b4099fb3.png)

5. Set eth1 to the LAN interface IP

![image](https://user-images.githubusercontent.com/70913875/212962029-29a7b83b-fc8c-4515-9423-70a9a6071e89.png)

6. Set eth2 to the OPT interface IP

![image](https://user-images.githubusercontent.com/70913875/212962433-40d788ff-8b1f-4dac-9cd1-1090d27911bd.png)

7. Set NAT source rules for the LAN & OPT networks to get to the WAN network

![image](https://user-images.githubusercontent.com/70913875/212965523-42e1d72c-8a1c-4425-a465-7cba5ac483bd.png)

![image](https://user-images.githubusercontent.com/70913875/212965914-ed83c146-ab3a-47a9-ac24-e4a7ad8fce02.png)

8. Set DNS forwarding allow-from and listen-address rules

![image](https://user-images.githubusercontent.com/70913875/212966951-3c0d1624-161a-4a4e-b6e9-7285fdbb7aa2.png)

## VRRP & Redundancy

* In this project, we have to configure VRRP & create a virtual address for redundancy between our two routers. Here are the steps I took below.

1. First, use the commands below to setup a vrrp group, interface, and address on vyos01 for both eth0 and eth1. 
```bash
set high-availability vrrp group wangroup7 vrid 157
set high-availability vrrp group wangroup7 interface eth0
set high-availability vrrp group wangroup7 address 10.0.17.107/24

set high-availability vrrp group langroup7 vrid 157
set high-availability vrrp group langroup7 interface eth1
set high-availability vrrp group langroup7 address 10.0.5.1/24
```

2. Do the same thing on vyos02, using the same commands to create the second redundant router.

## Port Forwarding

* In this project, we have to configure port forwarding for HTTP & SSH. These are the steps I took to achieve this.

1. On Vyos01, use the commands below to setup port forwarding for HTTP. 
```bash
set nat destination rule 30 destination port 80
set nat destination rule 30 description "HTTP to web01"
set nat destination rule 30 inbound-interface eth0
set nat destination rule 30 protocol tcp
set nat destination rule 30 translation address 10.0.5.100
set nat destination rule 30 translation port 80
```

2. On Vyos01, use the commands below to setup port forwarding for SSH.
```bash
set nat destination rule 40 destination port 22
set nat destination rule 40 description "SSH to web01"
set nat destination rule 40 inbound-interface eth0
set nat destination rule 40 protocol tcp
set nat destination rule 40 translation address 10.0.5.100
set nat destination rule 40 translation port 22
```

3. Make sure to use these same commands for each NAT rule on Vyos02 as well so Vyos02 can have port forwarding if it is the master router. 





