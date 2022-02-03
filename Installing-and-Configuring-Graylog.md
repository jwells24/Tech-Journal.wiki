# Installing and Configuring Graylog

### Installing the Dependents

* First, we need to ensure java is installed as all the packages require it, which we can do with this command: **sudo yum install java-<version_number>-openjdk-headless.x86_64**

* Next, we need to install mongodb. In order to do this, we need to create a repository in /etc/yum.repos.d/mongodb-org-5.0.repo. The file necessary in this repo is: [[Mongodb Repo File]]. 
