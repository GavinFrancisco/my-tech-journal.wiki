# Lab description
In this lab, we set up our DHCP and showed off its ability to give out IP addresses to systems on our network.
***

# Working notes 
This lab took a lot longer than it needed to but there was a lot of little errors that seem to give me a bit more of a headache then I would have liked... For starters, I could not even access the file needed to set up DHCP as it kept creating new files every time I tried to access the specific file. Then I saw that it needed to be dhcpd.conf not dhcp.conf. Then after a bit of set up later I ended up changing the networking setting on my Active Directory which then caused me to revert to a previous snapshot and redo old work...
This lab however was very important in showing how DHCP works and if you follow the steps correctly then DHCP is a very nice and easy network to set up.
***

# Tech terms
## DHCP handshake
Discovery, Offer, Request, and ACK is defined as the DHCP handshake as it is a back and forth between the server and a computer requesting an IP. This handshake starts off with the computer sending out a broadcast asking for an IP. The DHCP server picks up on this and offers the computer an IP. The computer then requests an IP from DCHP in which they ACK or acknowledge it and give me the network setting they request. 

## Scope
When setting up DCHP server, make sure you take into account how many possible users you may be dealing with at once. For example, Champlain College has a lot of students so it is important to make sure you have plenty of IPs for the college to make sure people are not waiting for a connection. Some may only a few connections like our VMS you should only have a few open IPS since most will remain open. 

## Lease
When creating a DCHP server it is important you create a lease amount and time limit. A lease amount is also called the scope and has been defined above. The time limit is also important as some networks will have a lot of users that come and go and want to make sure everyone gets an IP. This can be set by referencing the picture below, also note the time is set in seconds. 

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/ee60782e-baf0-4794-9c2d-0512b806877c)

***

# Problems that occurred and how to fix them
## FOLLOW INTRUCTIONS
1. When reading an assignment, it is very important that you do not change the IP on the wrong system
2. For example, do not change the IP on your Active Directory as this will mess up your entire network...
3. How to fix it? Revert to a previous screenshot and redo a lot of steps...