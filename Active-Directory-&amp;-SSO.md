# Active Directory & SSO

### Root CA & AD integration

1. First, we want to install the Root CA on our Windows server using powershell, using the commands below.
```bash
Add-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority -CAType EnterpriseRootCA
```

2. For our next task, AD integration, navigate to vcenter and access the administration tab.

![image](https://user-images.githubusercontent.com/70913875/218815457-73a4fb82-d98d-4464-9513-100b5ef9612e.png)

3. Select single-sign-on, and configuration.

![image](https://user-images.githubusercontent.com/70913875/218815637-b6dc4118-b7be-41db-812f-9427f80d5036.png)

4. Select Active Directory Domain, and Join AD. Put in the correct domain, username, and password to join the domain.

![image](https://user-images.githubusercontent.com/70913875/218816240-6eda0eaa-89b8-4273-b879-8cdce66e91a0.png)

5. Now, we need to reboot our node. Select Administration again on the side menu and navigate to deploymen, system configuration. Select your node and hit reboot node.

![image](https://user-images.githubusercontent.com/70913875/218816723-c8335dd2-caf7-409e-9964-556199dbdbfb.png)

### Creating a Vcenter LDAP user

1. First, create the organization structure below using AD Users & Computers on DC1.

![image](https://user-images.githubusercontent.com/70913875/218817297-4a1ae7a0-20fd-43e6-8f31-6c732915252b.png)

2. Next, add a user called 'vcenterldap' into the OU 'ServiceAccounts'.

![image](https://user-images.githubusercontent.com/70913875/218817633-df3b3154-cec5-460b-b96a-d354e3426bbc.png)

### Grabbing the DC1 Certificate

1. Move back to xubuntu-wan, and navigate to the terminal and connect to dc1 to view certs with the command below. If you see no certificates, reboot DC1.
```bash
openssl s_client -connect dc1:636 -showcerts
```

2. Copy and paste the certificate into a file on xubuntu-wan.

### Configure a secondary SSO provider

1. In Vcenter, on the side panel, navigate to 'Single Sign On', 'Configuration', and then 'Identity Sources'. Click on 'Add'.

![image](https://user-images.githubusercontent.com/70913875/219055389-74ac55a9-bc14-4af5-b83f-394d67941e4d.png)

2. Fill out the information, and make sure to add your certificate.

![image](https://user-images.githubusercontent.com/70913875/219057480-cbd0dae9-6107-463c-bca2-a10a1918ee06.png)

3. Next, navigate to 'Users & Groups' in 'Single Sign On'. Go to 'Users & Groups' and select add. Add the domain user you want to be able to log into vcenter, and now Single Sign On is working.

![image](https://user-images.githubusercontent.com/70913875/219059980-06a7cb65-6bb9-4df8-b63b-436a2291c9e6.png)

