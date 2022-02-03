# Working with a Switch

* For Week 2, I needed to set up multiple VLANs on multiple switches for our network. On a switch CLI, you start off at the top level command line. IN order to config, we type the command *config* to move deeper into the CLI in order to set configurations. When moving around, exit will bring you back to the top level.

## Adding and Configuring VLANs

* In order to add and name a VLAN, use this command: **vlan 10** & **name Students**. When accessing the config for a specific vlan, **interface vlan 10** will bring us into the config on CLI for that specific vlan, where we can set ports and change settings.

* Next, we need to designate the switch ports necessary for each vlan. This can be done using these two commands:
1. **(config)interface range FastEthernet 0/x-y**
2. **(config-if-range)switchport access vlan x**

## Trunk Ports

* In order for switches to communicate and send data between vlans on different switches, we need to configure trunk ports that act as a gateway between switches. Set a trunk port using the command: **trunk 0/1**