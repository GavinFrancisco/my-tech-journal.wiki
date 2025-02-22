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

Now lets configure DMZ-to-LAN 

![image](https://github.com/user-attachments/assets/7e181c4d-72a0-4182-b617-fabca6c3a683)

![image](https://github.com/user-attachments/assets/016b627d-da75-488c-9205-01c9f46a4227)

## WAN-to-LAN

As usual, allow traffic in and then well allow all outside traffic in order to access the internet without issue.

![image](https://github.com/user-attachments/assets/b8f31e5c-ade4-4ad9-8020-e86cdfa9b1df)

![image](https://github.com/user-attachments/assets/320cd80c-6f69-42bf-a0be-345e5d6e4d22)

As seen below, we got access.

![image](https://github.com/user-attachments/assets/3856cf16-2b95-4026-a6cc-ae26f38200fb)

Lets also allow wks01 to access web01

![image](https://github.com/user-attachments/assets/4b2182e0-47bb-4ca1-bcc0-02b5439ad9fc)

![image](https://github.com/user-attachments/assets/c60a041d-49c5-426e-8c04-9d5c4073a26a)

![image](https://github.com/user-attachments/assets/0f59f10b-b3ed-4b52-8096-9b6d24dde8f4)

Lastly lets allow ssh into DMZ, this will also allow us to test Wazuh to make sure its still receiving logs 

![image](https://github.com/user-attachments/assets/3dcad1df-ecba-4a84-8ba6-444e1d230685)

And now if we test it, we should see logs!

![image](https://github.com/user-attachments/assets/0a4e1ff7-89bb-4b6b-8c67-baa9a99a627e)

## Part 2: FW-MGMT

We're basically going to reuse all of our commands from the previous section and reuse them here on FW-MGMT

(Brief summary) Set the zone-policies, rule 20 is for allowing Wazuh logs to travel using port 1514,1515. Rule 10 is allowing wazuh to access web01 via the internet and rule 15 is allowing ssh. Lastly we allow all traffic to come back.

![image](https://github.com/user-attachments/assets/1a52143d-b373-464d-8352-eaed0aae952d)

![image](https://github.com/user-attachments/assets/c080e7ab-eafd-430a-9a02-10e885e1edd0)

Now lets run a few tests. First well wget the website, ping it, and then see if we can still see wazuh logs. 

![image](https://github.com/user-attachments/assets/00a7923e-a8de-4831-893e-8d75a8f9867d)

![image](https://github.com/user-attachments/assets/5c77d9e0-bd31-44a4-9aba-0f78c799904c)

![image](https://github.com/user-attachments/assets/99a786fb-299f-4283-9887-97f18466dc9d)


***
# Trouble Shooting and Problem Solving

So a problem I encountered pretty early on was this one (see image below) where my return IP address gets mangled.  

![image](https://github.com/user-attachments/assets/dd574f5c-347b-4fd4-8dfe-5946cae97a31)

So what was the problem? The firewall names are messed up! As seen below both the firewalls were named the same thing leading to no traffic being able to move through them. A simple fix, but one that took hours for me to notice!

![image](https://github.com/user-attachments/assets/b80fbd53-e9c4-4b31-b9d8-677edeabe6f8)

- Thank you Connor :)

