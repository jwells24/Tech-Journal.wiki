# Sysprepping Windows Server 2019

* For this wiki, we will be creating a new Windows Server 2019 box and prepping it for use with AD & DHCP. First off, refer to the [this entry](https://github.com/jwells24/Tech-Journal/wiki/Adding-ISO%27s-%26amp%3B-Networking) to pull down the Windows Server 2019 VM to the ISOs datastore so we can create the new VM.

### Creating and Sysprepping the VM

1. First, we need to navigate to "Create a new Virtual Machine" in ESXi and create a new virtual Machine. Make sure to use thin-provisioning, and use the Windows Server 2019 ISO. We will also be using ESXI 8.0, with default RAM and storage options. 

![image](https://user-images.githubusercontent.com/70913875/216069140-d7993bd7-9092-4082-bfb6-2a7335ec3211.png)

2. Navigate through the Windows Server boot setup, using the default options except for a few places. When selecting the OS, choose "Desktop Experience" like down below. Also, make sure to select "Custom Install" and select the only drive available. 

![image](https://user-images.githubusercontent.com/70913875/216069803-e5be3aca-f91f-48c0-9711-797e4dfe2fd4.png)


3. Once you reach the "Set Password" screen, enter audit mode by pressing **CTR + Left Shift + F3**. Now, you should be here.

![image](https://user-images.githubusercontent.com/70913875/216071888-ae9737db-9cbb-4103-97bc-1ca9c51b3d12.png)

4. Now, run powershell as an administrator and type the command below, sconfig, to enter configuration.
```bash
sconfig
```

5. First, in sconfig, change the Windows Update Settings to manual by choosing "Windows Update Settings" and selecting Manual.

6. Next, in sconfig, change the time zone to Eastern time so the time and date are correct.

7. Next, Search for All updates to your box and download/install all of the updates. Remember if the updates are stalling, hit enter a couple times in the terminal. 

8. Once there are no updates left, our next step is to install vmware tools for box. This can be done in ESXi using the screenshot below. Then, in the next screenshot, navigate to the DVD drive on your box and invoke setup64.exe. 

![image](https://user-images.githubusercontent.com/70913875/217115102-93e0583f-3ed4-4867-9de1-2f0ffd2f0048.png)

![image](https://user-images.githubusercontent.com/70913875/217115331-58b6a852-b545-4338-ad0d-cc2809392d95.png)

9. Our next task, in powershell running as an admin, is to pulldown the sysprep script into a notepad. This can be done using the command below.
```bash
wget https://linktoscript.com -OutFile windows-sysprep.ps1
```

10. The final sysprep script should look like the one below, make sure to uncomment and comment the correct lines. 
```bash
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
# a good time to complete via remote ssh
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Write-Host "Create a deployer user: Enter Password"
$pw = Read-Host -AsSecureString
New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
Add-LocalGroupMember -Group Administrators -Member deployer
Write-Host "Pull down unattend.xml and then sysprep the box"
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/unattend.xml -Outfile C:\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
Write-Host "Set Power to High Performance"
#powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```

11. Now, get the file ready for execution with the first two commands below, then run the script with the final command.
```bash
Unblock-file .\windows-prep.ps1

Set-ExecutionPolicy RemoteSigned

.\windows-prep.ps1
```

12. Restart the box, and then run the third to last line of the script in powershell to clean up sysprep. 

13. Lastly, remove the ISO file by going to VM settings in ESXi and changing the CD/DVD drive from **Datastore ISO file** to **Host device**. Now, the box is ready for us to configure it as a domain controller.

## Configuring DC1 as a Domain Controller

1. Now, with our box fully sysprepped, it is to time to set up the domain controller. First, we want to set our IP and get our box connected to the internet. Do this by editing the adapter settings like below. 

![image](https://user-images.githubusercontent.com/70913875/217118754-cdc20506-3539-45f5-91cb-573ac5844cda.png)

2. Change the hostname using the Windows Server GUI to dc1.

3. Now, SSH into the windows server after restarting from another box, xubuntu-wan, and let's install ADDS and DNS with the commands below.
```bash
Install-WindowsFeature -name AD-Domain-Services -IncludeManagementTools

Install-ADDSForest -DomainName jack.local -DomainNetBIOSName AD -InstallDNS
``` 

4. The computer should reboot, and you can log back in as the administrator. Now, we want to add some A & PTR Records in powershell. Below, I added A & PTR Records for three machines in our environment, and one PTR record for our domain controller using powershell. I also added a reverse lookup zone in the first line of code.
```bash
Add-DnsServerPrimaryZone -NetworkId "10.0.17.0/24" -ReplicationScope Domain

Add-DnsServerResourceRecordA -Name vcenter01 -IPv4Address 10.0.17.3 -ZoneName jack.local 

Add-DNSServerResourceRecordPTR -ZoneName 17.0.10.in-addr.arpa -Name 3 -PTRDomainName vcenter01.cyber.local

Add-DnsServerResourceRecordA -Name 480-fw -IPv4Address 10.0.17.2 -ZoneName jack.local 

Add-DNSServerResourceRecordPTR -ZoneName 17.0.10.in-addr.arpa -Name 2 -PTRDomainName 480-fw.cyber.local

Add-DnsServerResourceRecordA -Name xubuntu-wan -IPv4Address 10.0.17.100 -ZoneName jack.local 

Add-DNSServerResourceRecordPTR -ZoneName 17.0.10.in-addr.arpa -Name 100 -PTRDomainName xubuntu-wan.cyber.local

Add-DNSServerResourceRecordPTR -ZoneName 17.0.10.in-addr.arpa -Name 4 -PTRDomainName dc1.cyber.local
```

5. Our next goal is to enable remote desktop via powershell, which can be done with the commands below.
```bash
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0

Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

6. Next, we want to install DHCP services from powershell and configure it properly, which can be done with the commands below.
```bash
Install-WindowsFeature DHCP -IncludeManagementTools

netsh dhcp add securitygroups

Add-DHCPServerv4Scope -Name “Workstation Scope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active

Set-DhcpServerv4Scope -ScopeId 10.0.17.0 -LeaseDuration 2.00:00:00

Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain jack.local -DnsServer 10.0.17.4 -Router 10.0.17.2

Add-DhcpServerInDC -DnsName jack.local -IpAddress 10.0.17.4

Restart-service dhcpserver
```

