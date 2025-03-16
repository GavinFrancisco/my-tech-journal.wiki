# Lab description
In this lab, we focused on setting up port forwarding on our firewalls.

***
# Working notes

To start the lab, we need to get rid of our route which we set up during lab 1. Follow those steps and simply just click delete.

![image](https://github.com/user-attachments/assets/cdceb6ee-fd9e-4fed-b80f-b57e3584b59b)

Now starts the fun part, port forwarding! We need to allow rw01 to access web01 with port forwarding. Let's set up some NAT rules to our fw01 and if it works we should be able to see that the curl works successfully.

![image](https://github.com/user-attachments/assets/219a44cf-781b-44ce-a727-54f1c918d4cc)

![image](https://github.com/user-attachments/assets/a3e872d8-c96f-4961-920b-c5b68b087a2a)

Another big part of this lab is moving jump into the DMZ network. Lets first change the network adapter and jumps configuration file

![image](https://github.com/user-attachments/assets/cbd3c3ad-5b8c-400e-ae0a-8a27dbd8dd53)

Now that jump is moved, lets create a passwordless user that can only be logged in via ssh keys. We also need to set some port forwarding on fw01 so we can ssh into the user.

First our firewall rules, similiar to before but with ssh. We'll also disable other users sshing and make it only work for mgmt01

![image](https://github.com/user-attachments/assets/99e17327-43a8-40c5-89d6-800f63867b68)

Lets now create the keys in rw01 along with the passwordless user on jump. Its important to remember to create the directoires in our new user so that way we can store the keys there. Also for transferring the keys I sshed into both rw01 and jump on mgmt and Crtl C Crtl V. 

![image](https://github.com/user-attachments/assets/089a5f13-3b69-4882-90e5-04627e874ed4)

Now lets make a rule so we can ssh and port forward it into jump.

![image](https://github.com/user-attachments/assets/a84a28c5-e51f-4bab-98bc-0b03c817c71a)

It should be simliar to the command below where you can the key (-i) and then simply ssh.

![image](https://github.com/user-attachments/assets/9e71fc40-5996-45e6-8e07-df89247655e4)

Lastly lets create a super user, although not super needed right now. Its important to create a sudo user and a non-sudo user. In my case I already did this as I often make a new account rather than using the default one given.

![image](https://github.com/user-attachments/assets/ed82523c-90e8-45fc-8637-88ec9809dee4)


***
# Trouble shooting and Problem solving

Make sure you're awake or at least somewhat functioning as most of my problems arose from me being very tired doing this lab.