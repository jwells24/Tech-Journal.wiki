# Creating Local Admin Accounts

## Windows

## CentOS

## Ubuntu

* In Ubuntu, the commands and groups are slightly different than CentOS. The screenshot below shows how to add a user, and change the group of the user to sudo. This will give the new user sudo privileges. The last command sets the password of the new user. 

![addUserUbuntu](https://user-images.githubusercontent.com/70913875/156456471-517c3d50-2bc5-4f0a-b6da-5227c12e9f84.png)


## VYOS

* In vyos, it is pretty simple to add a user and set a password. All created users have sudo access, so we don't need to append them to a group. Use the commands below to add a new user, and don't forget to commit and save. 

![addUserVYOS](https://user-images.githubusercontent.com/70913875/156457112-72b435d5-9f9a-46e6-88ae-7f871da98600.png)


