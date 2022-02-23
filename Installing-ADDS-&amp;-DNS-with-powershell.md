# Installing ADDS & DNS with Powershell on Windows Server

* Below will be the commands in powershell to install ADDS and create your own domain on your windows server. 
The first command installs the AD domain services on your server.

![command2InstallADDS](https://user-images.githubusercontent.com/70913875/155416156-d9bd827f-f510-4c35-a162-5b08f68ba1db.png)

* This command should return a success message. Next, we use these two commands to first import the addsdeployment module, then we create
a new forest with the name of our domain, and install DNS.  

![command3InstallADDS](https://user-images.githubusercontent.com/70913875/155416909-82090e02-e5d9-491f-a045-172691621484.png)

Once this command completes successfully, you have created your own domain on your Windows Server.

## Add a computer to a domain using powershell

* In order to add a computer, run this command on the computer you want to add to the domain. Ensure that DNS records are
appropriate. When this command runs, input the username/passwd of a domain admin. Reboot the computer. 

![addComputerDomain](https://user-images.githubusercontent.com/70913875/155420428-e7542d0c-390f-449c-b63f-85419e736d9f.png)


