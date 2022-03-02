# Passwordless SSH Authentication - Windows to Linux

* The goal of this task is to create a passwordless SSH session between a windows box and a linux box. The first goal is to create a key in windows. Ensure you have openssh installed and enabled. To generate a key, we need to open powershell and use the following command:

![generateKeyWindows](https://user-images.githubusercontent.com/70913875/156450850-61414395-2401-45fd-8045-8a155a8085b4.png)

* You will be asked to complete a few prompts, then your key will be successfully generated. The key will automatically be saved to C:\Users\localaccount/.ssh/id_rsa.pub. champu
 