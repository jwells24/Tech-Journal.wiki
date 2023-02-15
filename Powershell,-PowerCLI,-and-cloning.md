# Powershell, PowerCLI, & Cloning

### Install Dependencies

1. First, we are going to install the dependencies for PowerCLI & Ansible onto xubuntu-wan, using the commands below.
```bash
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version

cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF

sudo snap install powershell --classic
pwsh

Write-Host $PSVersionTable

Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```