# Securing SSH to one Source

* In order to secure SSH using firewalld, the first thing we need to do is remove SSH as an allowed protocol from the default zone.
This can be done using the command below.

![removeService](https://user-images.githubusercontent.com/70913875/162815565-885462ee-e3ab-4947-bc06-cbc786c291c3.png)

* Once we have removed SSH from the default zone, we need to make a new zone and allow our trusted IP and SSH in this zone. The first command creates a new zone called 'trusted', and the second two commands add the trusted source IP and allow SSH as the only protocol to be used. 

![newZone](https://user-images.githubusercontent.com/70913875/162815888-a7aa81ff-1dcb-430d-a543-e4b3028c9dcb.png)
![addSources](https://user-images.githubusercontent.com/70913875/162815980-94b1365c-5639-4e25-8808-6b1386ef1fda.png)

* Now, all you have to is restart the firewall and you are all set. 
 