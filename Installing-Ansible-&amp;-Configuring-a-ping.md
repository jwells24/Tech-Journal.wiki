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

### Pinging a host and running a playbook.

* All Ansible files can be found [here](https://github.com/jwells24/Tech-Journal/tree/master/SEC-480/ansible).

1. In order to run a playbook, we need to have our playbook files and a variables file. My playbook and variable files for this week can be found in the code section of this tech-journal. Below is the syntax for running a ping in the command line.
```bash
ansible vyos -m ping -i ansible/fw-blue1-vars.txt --user vyos --ask-pass
```

2. Below is the syntax for running a playbook in the command line.
```bash
ansible-playbook -i ansible/fw-blue1-vars.txt --user vyos --ask-pass ansible/vyos-config.yml
```