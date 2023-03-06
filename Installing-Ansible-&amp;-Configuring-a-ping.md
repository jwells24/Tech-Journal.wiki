# Installing and Configuring Ansible

* In this tech journal entry, we are going to be installing ansible and configuring it. 

### Installing Ansible

1. First, install all of the dependencies and ansible itself with the code below.
```bash
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

2. Next, Create a shell config file for ansible with the code below.
```bash
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```