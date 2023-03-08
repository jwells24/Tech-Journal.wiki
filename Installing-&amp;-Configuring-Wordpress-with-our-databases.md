# Installing & Configuring Wordpress with our databases

* For this tech journal entry, we will be installing Wordpress on our web01 & web02 servers and getting wordpress to communicate with our database servers.

### Installing & Configuring Wordpress

1. First, we want to create a database and user in MariaDB for our Wordpress installation. Use the commands below, in MariaDB, to create a database and user for our wordpress installation. 
```bash
$ mysql -u root -p

CREATE DATABASE SEC440;

CREATE USER wpadm@localhost IDENTIFIED BY 'password';

GRANT ALL PRIVILEGES ON wordpress.* TO wpadm@localhost IDENTIFIED BY 'password';
FLUSH PRIVILEGES;
```

2. Next, we want to actually install Wordpress on our system. Use the commands below to do this. Make sure to be in the var/www/html directory. 
```bash
wget -q -O - "http://wordpress.org/latest.tar.gz" | sudo tar -xzf - -C /var/www/html --transform s/wordpress/example.com/

sudo chown -R apache: /var/www/html/example.com
```

3. For this example, we also need to edit our /etc/httpd/conf.d/ directory and add a configuration called 480jpw.com.conf. Make the file look like the one below. We are basically creating a virtual host in Apache for our wordpress site. 

![image](https://user-images.githubusercontent.com/70913875/223607266-65689843-756c-43a7-83ce-4923d8dadcbc.png)

4. Once this is complete, our web server should be serving wordpress at the host ip. Navigate to the host IP and complete the configuration for wordpress there. 

![image](https://user-images.githubusercontent.com/70913875/223608158-1830d744-f08a-4a8e-a096-c142c50342a4.png)
