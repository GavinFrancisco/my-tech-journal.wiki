# Lab description

In this lab we better configured our firewalls by shutting down the traffic between the network and then configuring so we can control it better. 

***
# Working Notes

(Some screenshots will be ssh and others will be from the box. My machine was bugged for a while and I ended up fixing it with a simple reboot)

## Pre-lab check up

Its very vital to this lab to ensure all your systems can communicate with one another. If they can't it becomes much harder to trouble shoot along with even getting them working. Below is a few screenshots of what should be working and communicating. 

![image](https://github.com/user-attachments/assets/c4bae5e7-5849-4673-a6ae-a7fa96375f65)

![image](https://github.com/user-attachments/assets/eff1be79-89b1-4190-ada2-806a7b9dfc33)

![image](https://github.com/user-attachments/assets/45c51ec5-2520-4074-ad5b-34eb6d444cfa)

![image](https://github.com/user-attachments/assets/89d35b67-5dcb-4697-bd4e-c3468dfda337)

## Part 1: FW01

Starting off on this lab you may run into an error like the one below. This is because we didn't set up our zone-policies! Lets do that real quick and then we can start our lab.

![image](https://github.com/user-attachments/assets/6007571a-96b8-4eb3-8c97-1af6ee3b9895)

![image](https://github.com/user-attachments/assets/e8bd31be-2933-497e-af57-4f7bd728badd)

Now we can actually set some firewall rules, lets set a few for our WAN-to-DMZ 

### WAN-to-DMZ

![image](https://github.com/user-attachments/assets/7c117606-5a75-453d-965d-138bcb5e2ae3)

We also need those zone-policies!

![image](https://github.com/user-attachments/assets/3ac81afe-8c88-46fc-8fbc-64e253f3a01b)

If you done it correctly you should see a failed ping packet from rw01 to web01

![image](https://github.com/user-attachments/assets/030e6b2c-5a15-4c25-8488-bd2020a71fc7)

Now lets set up the firewall so that way we can access our web01 page and use a wget to get it.

![image](https://github.com/user-attachments/assets/cde8ccf5-d355-4ad2-be1b-313d6b979128)

Although the screenshot above is correct, we need to allow traffic back through the firewall!

![image](https://github.com/user-attachments/assets/bee3e229-cacc-4c96-8abe-9ebfd29548ed)

Now you should be able to access the website

![image](https://github.com/user-attachments/assets/5fa9a65a-0430-4fc0-ae0b-e2e002ded284)

![image](https://github.com/user-attachments/assets/d03504ee-d83e-41d3-a810-abf14e4ae4f6)

### LAN-to-DMZ

The first part of setting up LAN-to-DMZ/DMZ-to-LAN is mainly focused on wazuh logs. Wazuh uses port 1514,1515 in order to send and receive traffic. We can cat out our log file in the firewall in order to see the traffic (which is really helpful for trouble shooting!)

![image](https://github.com/user-attachments/assets/52cf757f-4bc6-4a93-bcd7-fdf0ece43161)

![image](https://github.com/user-attachments/assets/ba635e69-21dd-48bc-b386-a98e66c08bb7)

Lets also set up the traffic so it can come back through the firewall too. A simple command but very important!

![image](https://github.com/user-attachments/assets/5c61e49d-0faa-4066-947d-32eceba4ca03)

### DMZ-to-LAN



## Part 2: FW-MGMT



***
# Trouble Shooting and Problem Solving

So a problem I encountered pretty early on was this one (see image below) where my return IP address gets mangled.  

![image](https://github.com/user-attachments/assets/dd574f5c-347b-4fd4-8dfe-5946cae97a31)

So what was the problem? The firewall names are messed up! As seen below both the firewalls were named the same thing leading to no traffic being able to move through them. A simple fix, but one that took hours for me to notice!

![image](https://github.com/user-attachments/assets/b80fbd53-e9c4-4b31-b9d8-677edeabe6f8)

- Thank you Connor :)

