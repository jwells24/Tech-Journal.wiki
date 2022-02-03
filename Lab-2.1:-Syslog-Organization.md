# Syslog Organization

* In this lab, our primary focus was to organize the logs that our log server was getting, as well as point more logs towards the way of log01. 

* Our first objective was to set up secure SSH between rw01 and the VYOS router, which is detailed in the 'SSH Key Based Authentication' document, under the SEC-350 page. 

* Next up, we configured Dynamic File naming using a drop-in config file. This file was placed on log01, and enabled dynamic naming of files based on timestamps and the machine where the log originated from, providing for easy organization. 

* Next, we configured the sending of Authpriv messages from our VYOS router and web01 to our log server. This allowed our log server to view log in failures and successes.  