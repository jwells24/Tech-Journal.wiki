# How to Install & Configure a Certificate Authority on Rocky Linux

* First, we want to install extra packages and install easy-rsa. This can be done using the two commands below.

* Once we have these two things installed, we need to make a directory for easy-rsa and link it to the initial installation. This can be done using the two commands below.

* Next, we initialize the PKI in our easy-rsa directory with the commands below.

* The next step is to access the easy-rsa directory, and create a file in the directory called vars. Below is a copy of how the new file should look, with all the information added in including the details of our CA. 

![setVars](https://user-images.githubusercontent.com/70913875/162823282-94424069-c4e5-47fc-bb5b-2597e2661ff6.png)

* Once the vars file is set, build the CA using the command below. This creates our public cert file and our private key. 

* 