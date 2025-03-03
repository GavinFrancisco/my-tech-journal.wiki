# Lab Description

In this lab, we downloaded mod_security and applied it to web01.

***
# Working Notes

To get mod_security in web01, we need to create a temporary firewall rule so that we can pull all the needed packages in order to get mod_security working.

![image](https://github.com/user-attachments/assets/75f3a3ad-72bc-459f-8492-4e7cf87bca80)

Now lets download mod_secrutiy and make sure its running 

![image](https://github.com/user-attachments/assets/f97aa44f-6a58-4146-993d-260788bc84db)

Now that its running, lets create a reverse_shell php and do some test! With our shell, lets try to access a restricted file and see what happens!

![image](https://github.com/user-attachments/assets/27ff357a-108f-44f0-8177-9d7d11969c57)

Now that we are created an issue, it should create a log in both Wazuh and web01

![image](https://github.com/user-attachments/assets/d1891e96-10d7-4096-b7e6-bec4d361224b)

![image](https://github.com/user-attachments/assets/3b29fbe8-0172-429a-a598-7723334e7cf9)

***
# Trouble shooting and Problem solving