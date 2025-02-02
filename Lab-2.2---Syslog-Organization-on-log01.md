# Lab Description

In this lab, we set up mgmt01 and changed our log system in order to show failed ssh attempts. 

***
# Working Notes

## Step 1: setting up mgmt01

This will be very similar to rw01 as they are both Ubuntu boxes. Well also need to change a few firewall rules in order to ensure it can get outside connections. The first picture its configurations 

![image](https://github.com/user-attachments/assets/f56f2c7c-9bf2-4f8a-9ab1-066995d8ae29)

Next is our new firewall rule. Whats nice here is that we can ssh into our firewall, adding rules and testing them all without leaving the box. 

![image](https://github.com/user-attachments/assets/47c7ed3d-79c9-41e7-ad14-0994cdee6120)

![image](https://github.com/user-attachments/assets/97eeffe0-a023-4563-b55c-06ffb926a488)

Once we are set up with those, well create a keypair in order to allow mgmt01 to sign into log01 easily. Although I did this backwards (was on log01 and ssh into mgmt01) it would have also worked in the other way around. Now mgmt01 and Log01 can log into one another without the need of a password (still requires the passphrase)

![image](https://github.com/user-attachments/assets/95a2936e-9fbd-48cc-9ecd-2cbb44ab27b0)

## Advancing our log server

Right now our log server takes pretty basic requests, were going to pull some given code and add it to our log server in order to separate log messages. As always, make sure you restart your server too in order for the patch to go through. 

![image](https://github.com/user-attachments/assets/c7fb41d3-b6f2-42d3-94d3-c3fc0615f803)

We can now send out a test ping with web01 and see that its now sorted into its own section. Along with a time stamp

![image](https://github.com/user-attachments/assets/5eaf8b86-4ed1-4075-9cfa-a69d746cf6c8)

![image](https://github.com/user-attachments/assets/6c36d47c-c681-44b8-90e8-bf727dfd0b22)

## Failed SSH logs

With this new log patch we can also see failed ssh attempts across our server, which can be helpful to look for threats within our network. First thing, we need to add log01 as an authorized privilege user in order to receive this logs. This is easy as we just need to add one line of code in our original file seen below.  

![image](https://github.com/user-attachments/assets/5ee704da-f90b-4345-85b1-fae37a7f032d)

Now lets create some logs by failing our sign a few times. 

![image](https://github.com/user-attachments/assets/8dd55c3d-fb2c-415e-8b21-6ac542ce2d26)

As we can see, the failed logs are now here. 

![image](https://github.com/user-attachments/assets/bb9bf370-c115-47cf-9cbc-715c75e3dd31)



***
# Trouble Shooting and Problem Solving

This lab required using google remote sessions, however, no matter what I tried or did I could not get the program to run in order to get Chrome remote set up. 