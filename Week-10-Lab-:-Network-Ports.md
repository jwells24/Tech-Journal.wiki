# Week 10 : Network Discovery

## Exercise 1
SUBMISSION: Open a command prompt and run the command ipconfig /all and put the output for **ONLY** your LAN IP address in your GitHub submission and put two asterisks next to your IP address, Physical Address, Subnet Mask, and Default Gateway.

1. LAN IP: **184.171.154.98**
2. Physical Address: **30-9C-23-47-D7-F1**
3. Subnet Mask: **255.255.255.0**
4. Default Gateway: **184.171.154.250**

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.1.32/27, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "27" as the "Mask Bits."  List the range of IP addresses you can scan.

* **192.168.1.33 - 192.168.1.62**

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.4.0/255.255.255.0, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "255.255.255.0" as the "Subnet Mask." List the range of IP addresses you can scan.

* **192.168.4.1 - 192.168.4.254**

## Using Zenmap

SUBMISSION: What is the nmap command displayed in the Command window?

* **nmap -sn 184.171.154.1 - 184.171.154.254**

SUBMISSION: Look at the Nmap Options Summary Page. What does the option –sn specify?

* **-sn specifies a ping scan - disable port scan**

Click Scan and wait for your scan to complete. Provide a synopsis of your results including:
* the number of hosts scanned
* the number that are up
* how long the scan took.

1. **256 hosts scanned**
2. **50 host up**
3. **13.18 seconds**

## Quick Scan

SUBMISSION:What is the nmap command displayed in the Command window?

* **nmap -T4 -f**

SUBMISSION: Look at the Nmap Options Summary Page. What do the options –T4 and -F mean?

* **-f fragments the packets, -T4 sets the timing template to 4**

SUBMISSION: Click Scan and wait for your scan to complete. Provide a synopsis of your results (use the table below) including:

* the number of hosts scanned
* the number that are up
* how long the scan took
* explain what is different about these results versus the ping scan.  Provide details in your response.  What specifically is different?

1. **256 hosts scanned**
2. **50 hosts up**
3. **212.99 seconds**
4. **The quick displayed more information about some ports, for the ones open or filtered it displayed the service using it. It had information on every port that was open when it scanned.**

## Regular Scan
Click the Scan menu and open a new Window. Set your target to the same range used above and set the Profile to Regular Scan.
SUBMISSION: What is the nmap command displayed in the Command window? 

**nmap 184.171.154.1**

SUBMISSION: Click Scan and wait for your scan to complete. Provide a synopsis of your results including:
* the number of hosts scanned
* the number that are up
* how long the scan took
* The synopsis for this section must compare the results with the results from above and emphasize any differences. (What differences are there between this scan and the “Quick Scan.”) 

1. **256**
2. **48**
3. **673.8 seconds**
4. **The regular scan is a more comprehensive scan than the quick scan, and lists more information about each open port and the processes that are using these ports.**

## Service and OS Detection


SUBMISSION: Choose each of these profiles and record the nmap commands. Use the Options Summary Page to compare the options used by each.

### Intense Scan
* -A option: **Enables OS Detection, version detection , script scanning, and traceroute**
* -v option: **Prints the version number**

### Quick Scan Plus
* -sV option: **Probes open ports to determines service/version info**
* -O option: **Enables OS Detection**
* --version-light **Limit to most likely probes**

Which host on your network has the most network ports open?  (You may see more on your own hosts because you are scanning from it so exclude your system).

* **Host: 184.171.154.61**

Why did we start this assignment with a ping scan first?

* **We started with a ping scan to get a basic overview of all of the hosts, and to get familiar with zenmap.**



