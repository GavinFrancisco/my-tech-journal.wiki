# What did we do in this assignment? 
In this lab, we figured out how to split up a network, connect machines on different routers, and confirmed that machines could communicate over different routers
***
# Useful commands
### As seen below, this is the network we split up. We start off with 172.16.0.0 and split it up into 6 different pieces of a network. 
![Screenshot_20230309_063319](https://user-images.githubusercontent.com/113852568/224186081-1f2c9952-b14d-40aa-b0d4-f8b28b07317c.png)

### When using RIP in a router
- It is very important to list every network address connected to the router
- Also if you are using CIRD below /24, make sure to put your router in RIPv2
### How to get RIPv2
- Click on RIP in the router
- Click on the command prompt
- type version 2

***
# Any problems arise
### Subnetting
This was the pain in this assignment, however it did allow me to learn some helpful information for the future. The table below is a very helpful chat that can easily example what subnet to use as long as you know the CIDR
- Every 8 bits, move over a decimal: 
    Exmaple - /8 = 255.0.0.0 /16 = 255.255.0.0. /24 = 255.255.255.0 /32 = 255.255.255.255
- All subnets can consist of any of the following numbers:
    128,192,224,240,248,252,254,255