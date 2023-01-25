# Creating our VYOS firewall

### Creating the box

1. Navigate to the Virtual machines tab, and select create a new virtual machine. Fill out the prompts and select your ISO, storage, and other prompts. Make sure to trim ram and memory if necessary, as well as selecting thin provisioning for the hard drive. Hit finish when complete.

![image](https://user-images.githubusercontent.com/70913875/214592396-6127d711-6421-46d6-a139-1df5b8dd9255.png)

### Installing VYOS Image

1. Once your VYOS virtual machine has been created, power on the machine and log into the vyos user with password vyos. Once you have logged in, type **install image** to begin the image installation. Use the default inputs for all of the prompts, and set a simple password. Restart the box once the login has been completed. 

![image](https://user-images.githubusercontent.com/70913875/214594959-4a853852-bc88-490b-8967-f581ccbb4413.png)

### VYOS Configuration

1. After the restart, look at the interfaces with the command show interfaces. Our first step is to remove the hw-id's of the interfaces using the command below.

* **delete interfaces ethernet eth0 hw-id**

2. Next, we want to give our first interface, eth0, a dhcp address using the command below.

* **set interfaces ethernet eth0 address dhcp**

3. Next, we want to set our ssh listen-address to ssh is working with the command below.

* **set service ssh listen-address 0.0.0.0**
