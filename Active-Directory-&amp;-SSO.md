# Active Directory & SSO

### Get LDAPS Running

1. First, we want to install the Root CA on our Windows server using powershell, using the commands below.
```bash
Add-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority -CAType EnterpriseRootCA
```

2. 