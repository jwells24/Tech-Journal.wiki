# Syncing time on Windows

* On windows servers, you need to ensure that you are using synchronized time between your systems.
The commands detailed below are to be used in powershell on your management server. These commands set a mutual
time server to use and tells w32tm to sync using this server. Then, you restart the w32tmtime service. The last two commands
resync the time server and get a proper time for the server.

![timeSync](https://user-images.githubusercontent.com/70913875/155430598-d82b5135-f3a5-425e-8b8b-9f4c30c4468d.png)

