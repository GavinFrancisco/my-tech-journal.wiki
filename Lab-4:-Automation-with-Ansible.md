# Lab Description
For this lab, we are working with Ansible in order to create and set up our new machines
***

# Working Notes

***

# Problems and Solutions
## Installing OpenSSH.Server on windows
- For some reason, the openssh.server does not like to play nice and needs some special steps in order to get it up and running. 

Step 1: Go into services in windows and scroll down into you find Windows Update, now set it to automatic and start the service. Then you'll have to restart your computer in order for everything to take affect. 

Step 2: Now go into powershell and run the commands below. The commands below are installing the service, starting it, changing its type to automatic so that it will always run when needed, and the last two lines are for setting the services values

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:SOFTWARE\OpenSSG -Name DefaultShell -Value "C:Windows\System31\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
Step 3: Try to ssh into your system! 