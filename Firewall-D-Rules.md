# Securing SSH to one Source

* In order to secure SSH using firewalld, the first thing we need to do is remove SSH as an allowed protocol from the default zone.
This can be done using the command below.

![removeService](https://user-images.githubusercontent.com/70913875/162815565-885462ee-e3ab-4947-bc06-cbc786c291c3.png)

* Once we have removed SSH from the default zone, we need to make a new zone and create our rich rule inside of it. In the first command, we are creating a new zone called trusted. In the second command, we are creating our rich rule inside of the new zone. Follow the format of the rule in this command and remember you can reject or accept in a rule, and add ports. 

![newZone](https://user-images.githubusercontent.com/70913875/162817516-1f38c024-9540-4f6b-9896-c899bc0386e7.png)
![richRule](https://user-images.githubusercontent.com/70913875/162817735-f0bffa87-32cd-4abe-8aa2-1980cbd676e0.png)

* Once you have added your rule allowing SSH through one source, you just need to reload the firewall.  