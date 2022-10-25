# Lab 7.1 - Walkthrough

* In the lab for this week, we tackled exploiting a new system from no access all the way to root privilege's. The system we were exploiting this week was called "Pippin". 

### Recon

* The first stage of the lab was reconnaissance. The first objective was to find any open ports that we would be able to exploit, as well as service versions. I did this using the nmap command below, and from this scan we were able to find three open ports running OpenSSH, ftpd, and Apache respectively.

![image](https://user-images.githubusercontent.com/70913875/197668351-a3e48e43-294a-4ca4-992f-d5fdbc653ba9.png)

* The next step of reconnaissance was to explore these three ports and understand how they could be exploited. The Apache server was running mediawiki and providing an webpage for said wiki. The ssh was locked, but the ftp port was running an anonymous FTP server. This would allow us our point of entry into the system and a lot more information. 

### Initial Exploitation

* Using the ftp server as our initial vector of exploitation, we are able to read and upload different files to the ftp server. This allowed me to create a script containing a backdoor and upload it to the /upload directory of the web server. Once the script was there, we were able to access the script from the web page and gain access to the /etc/passwd file. This file contained useful information such as usernames and other hidden services.   