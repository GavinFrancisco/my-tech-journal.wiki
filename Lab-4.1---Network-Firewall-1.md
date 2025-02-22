# Lab description

In this lab we better configured our firewalls by shutting down the traffic between the network and then configuring so we can control it better. 

***
# Working Notes

## Pre-lab check up

Its very vital to this lab to ensure all your systems can communicate with one another. If they can't it becomes much harder to trouble shoot along with even getting them working. Below is a few screenshots of what should be working and communicating. 

![image](https://github.com/user-attachments/assets/c4bae5e7-5849-4673-a6ae-a7fa96375f65)

![image](https://github.com/user-attachments/assets/eff1be79-89b1-4190-ada2-806a7b9dfc33)

![image](https://github.com/user-attachments/assets/45c51ec5-2520-4074-ad5b-34eb6d444cfa)

![image](https://github.com/user-attachments/assets/89d35b67-5dcb-4697-bd4e-c3468dfda337)

## Part 1: FW01

Starting off on this lab

## Part 2: FW-MGMT



***
# Trouble Shooting and Problem Solving

So a problem I encountered pretty early on was this one (see image below) where my return IP address gets mangled.  

![image](https://github.com/user-attachments/assets/dd574f5c-347b-4fd4-8dfe-5946cae97a31)

So what was the problem? The firewall names are messed up! As seen below both the firewalls were named the same thing leading to no traffic being able to move through them. A simple fix, but one that took hours for me to notice!

![image](https://github.com/user-attachments/assets/b80fbd53-e9c4-4b31-b9d8-677edeabe6f8)

