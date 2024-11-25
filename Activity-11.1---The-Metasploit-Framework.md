# Class activity description

In this class activity, we went back to previous labs in order to exploit exploits using [[msfconsole]] or metasploit. Do note I will not being going into as much detail as these exploits have already been documented. For more information, please go to [[msfconsole]] for indept commands and [[Activity 4.1 - Exploiting cupcake]] + [[Lab 10.2 - Exploiting Nancurinir]] for exploits.

***
# Working Notes

## Exploiting Cupcake

Since the lab and exploit are known, we can skip the recon step since that information is already known. Moving right into metasploit, we can search for apache and cgi exploits in their shared database folder. Seeing that we found two, lets run `msfconsole` and start the hack.

![image](https://github.com/user-attachments/assets/dde62a50-d6fc-46c5-b1c6-5888fcbee8e1)

Lets select our exploit and see what information we need to feed it with the `options` command. This is a very critical step as by default, it doesn't know what to do

![image](https://github.com/user-attachments/assets/91f1337a-8022-4290-8e7c-724f05b49b81)

Lets set the values and then exploit! If successful, this should show us in meterpreter and now we can create a shell to ensure everything is working.

![image](https://github.com/user-attachments/assets/a901a3de-11d0-4132-8040-3875dc3b1335)

![image](https://github.com/user-attachments/assets/3f6ce4d4-e3cf-43d6-8ca8-039627f0c1cc)

With this, lets leave and upload our dirty cow in order to create a sudo user named firefart.

![image](https://github.com/user-attachments/assets/185924e9-f5e6-4ba3-b05e-eee7889eb043)

![image](https://github.com/user-attachments/assets/90734607-0611-4dca-a374-68ccebbf51dc)

![image](https://github.com/user-attachments/assets/83388573-977c-4ccb-acd7-1089c8ce6b21)

## Exploiting Nancurinir 



***
# Trouble shooting

An important tip is to not close out of a job while its happening, wait for the exploit to complete or fail as if you CTRL Z out, the job will run forever causing you to not be able to use the same port. 

![image](https://github.com/user-attachments/assets/52554098-5a39-4618-ae9e-c117bf033950)

There is a work around however as you just need to kill the connection. Do this by first figuring out the connection PID using `lsof -i :[port number]` to show the active job as seen below.

![image](https://github.com/user-attachments/assets/09cb7d63-083f-443c-b0f8-68078f220f70)

Now run `kill -9 [PID number]` and you'll see its gone! Now you can rerun the job and connect successfully.

![image](https://github.com/user-attachments/assets/4981ad8f-2ce8-4623-8395-ed0deef21b10)
