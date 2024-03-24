# Lab Description
For this lab, we focused on group policy between [[wks01 - Work station one]] and [[mgmt01 - Management]].
***

# Working Notes
Although this lab was shorter than usual, it was still a great learning point and as always, helped enhance my trouble shooting skills. First things first, I did a bit of scripting in Powershell in order to create an new OU, move objects into it, and then delete the old OU that held them. This is shown with the script code below

```
New-ADOrganizationalUnit -Name "Software Deploy" -ProtectedFromAccidentalDeletion $False
Get-ADComputer WKS01-GAVIN | Move-ADObject -TargetPath 'ou=Software Deploy,dc=gavin,dc=local'
Get-ADUser gavin.francisco | Move-ADObject -TargetPath 'ou=Software Deploy,dc=gavin,dc=local'
Remove-ADOrganizationalUnit -Identity "ou=Test OU,dc=gavin,dc=local" -Confirm:$False
```

Now that I've hence my PowerShell skills a little, lets focus on group polices next. For starters, I allowed mgmt01-gavin to be a file shared server and created a new shared folder called Software and placed a putty installer into it. Now in wks01-gavin, we can access the file and take a snapshot of it for our deliverable. 

Lastly we created a group policy that would auto install the putty into wks01-gavin. I did this by simply giving mgmt01-gavin group policy permissions. Now going into the group policy section, I created a new rule that stated that putty has to be downloaded on all systems in this group. Doing that, we move back over to wks01-gavin, and use `gpupdate /force` in order to enforce this rules
***

# Problems and Solutions
## Why doesn't my shared drive show up?
- I do not have a current solution for this however, if it is shared then you have access to it. Just simply input the file path

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/3a23faae-3dcc-4d77-8b8d-8629c7525928)

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/ac24b83f-3239-4ebd-a660-fd469f76f687)



## How to get OU information
- `Get-ADOrganizationalUnit -Filter 'Name -like "*"' | Format-Table Name, DistinguishedName -A`
- The main importance of this is to get the DistingushedName as we can set values on certain OU with that info, as seen below.

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/9612567f-5524-4c18-8327-db892e91cd75)


## HOW TO DELETE YOUR TEST OU 
- It is very important to remember that accidental deletion in a thing in windows and is rather annoying when you create a ton of test OU and then can't delete them. The nice easy solution to this is either 
1. When creating the OU, end it with `-ProtectedFromAccidentalDeletion $False`
2. If the OU has already been created, simply use `Set-ADOrganizationalUnit -Identity "OU Info here" -ProtectedFromAccidentalDeletion $false`
