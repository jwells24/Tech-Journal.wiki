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

2. 