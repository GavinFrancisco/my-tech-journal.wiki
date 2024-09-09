# Lab desciption
In this lab, we focused on targeting our [[Windows01 - Eth Hack]] machines with tools like [[nmap]] and a little bit of [[xfreerdp]].
***
# Working notes

To start off the lab we had to boot into our windows systems so our kali systems could target it with nmap and xfreerdp. Once we can could confirm it was up and we also enabled Windows Remote Desktop so we could use xfreerdp against it. Below is a screenshot of xfreerdp being used, when running this script it will boot out the user signed in and sign us instead, giving me full control on the windows system via Kali. 

![image](https://github.com/user-attachments/assets/1bc783a6-832d-4e3b-80ec-16207b0372b0)

For the rest of the lab we focused more on using commands with nmap, below is a few screenshots with descriptions on what the command does. 

## -p 
The command here `-p` is used to define the port. The picture below is using a range of ports but you can just set it to one port too as you'll see in other photos.

![image](https://github.com/user-attachments/assets/cf0befcd-915a-4e08-865a-5740b6171f07)

## -sV
The command `-sV` is used to collect more port information as seen below. 

![image](https://github.com/user-attachments/assets/60aad3b7-c2ed-424b-a7be-5cc7af3cccc4)

![image](https://github.com/user-attachments/assets/65a22a14-4f0e-472d-a6a2-416380c60b6b)

## -A
The command `-A` is known as an aggressive scan or also an All scan as it pulls from multiple other commands to get information to you. It pulls information like traceroute, scripts, OS, and the version of the system.

![image](https://github.com/user-attachments/assets/0f83d091-b852-4b23-b340-fe4b885e5a7a)

Lastly you can also combine some of these commands in order to get a either more focused data or more data in general as seen below as I use all the commands together and get all the information I need about my windows system!

![image](https://github.com/user-attachments/assets/c637c448-245d-4fbc-96ed-7bed4858ddb0)
![image](https://github.com/user-attachments/assets/21b391de-34f6-46a3-b5e4-1a1e0e942eb1)


***
# Trouble shooting / problem solving
No problems reported! Other than fighting viewportal to work... who would have guessed that working in two virtual machines would be so slow!