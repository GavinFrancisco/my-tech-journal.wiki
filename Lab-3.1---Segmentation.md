# Lab Description

In this lab, we segmented our network by adding a firewall in between, creating MGMT and LAN. We also shut down our log server and replaced it with a new JUMP box that will be using Wazuh

***
# Working Notes

There are 4 new boxes we'll set up during this lab which are Wks01, mgmt02, Fw-mgmt01, and JUMP. For starters, lets set up wks01 and ensure its got a proper connection to the network and internet along with creating a named admin user.

![image](https://github.com/user-attachments/assets/ca15d876-ff5a-4a47-ada0-f411acf46b87)

![image](https://github.com/user-attachments/assets/65d428e9-1ee3-4bd8-9297-2fd3276e5049)
 
Now lets set up a connection so our new MGMT network can talk outside our network (aka internet access). 

![image](https://github.com/user-attachments/assets/4fed01a3-a76c-438f-943e-4eb27f702944)

Speaking of MGMT, lets set up our new firewall!

![image](https://github.com/user-attachments/assets/45da8729-8908-4c1f-ba35-7984371ea4e0)

![image](https://github.com/user-attachments/assets/242f5261-1981-48bc-a1c6-74146fa68403)

Lets also make it so the two firewalls can talk to each other As always, ensure you commit and save!

![image](https://github.com/user-attachments/assets/60a2da11-7fbe-4653-90b2-08f756574f5b)

Lets also set up out MGMT02 while were at it, and if all worked well we should see internet access between the firewalls.

![image](https://github.com/user-attachments/assets/0e4a49db-e142-42bf-9926-401ebb8abc84)


***
# Trouble Shooting and Problem Solving