# Lab Description

In this lab, we focused on creating and setting up a DHCP server to statically give out IPs to a network

***
# Working Notes

Final network below

![{B21F629D-4A96-4640-910E-8746DDC51213}](https://github.com/user-attachments/assets/6b83ffcd-aa84-4a07-81ff-a261a7ed3c6e)

To start, well create a DHCP server give it the IP address 10.8.10.2. Next well set up the DHCP configurations below, well want to name these the same as the VLANS in order to ensure that the right packets go to the right computers. Below is a screenshot of the configurations.

![{7F933AB5-4AD0-4813-A863-2982CCCA576E}](https://github.com/user-attachments/assets/3cb153e5-e8a1-4585-b6cc-4c5ff0b6e02f)

Now we need to set up the allow the DHCP packets to go through the East Core Switch, well do this by going into command line. Then select the VLAN network and allow DHCP help as shown below in the screenshot. 

![{8634C272-756D-4F8B-8BFD-B7CCDB418AFB}](https://github.com/user-attachments/assets/5a366b87-9d40-4ca2-8828-1cc10fc80ddf)

Then if all worked well, you should be able to refresh all the IPs within your network or configure them to DHCP. As seen below with a few test PCs.

![{E594F238-AB7A-430A-B113-C31948927458}](https://github.com/user-attachments/assets/cc226e2e-fe8e-48b5-bcfb-53b0d898c93a)

![{13050509-5721-4E11-BB41-726C903F122D}](https://github.com/user-attachments/assets/832c7552-d018-4eed-b446-4f77e1bbb76f)

![{3B4C2218-B558-401C-86E0-0E43106DBBB8}](https://github.com/user-attachments/assets/42770277-a51d-42b9-8540-ea7e6c133695)

***
# Trouble Shooting and Problems