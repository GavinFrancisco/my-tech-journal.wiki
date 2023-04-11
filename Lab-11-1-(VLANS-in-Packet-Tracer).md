# What did we do in this assignment? 
In this lab, we set up VLANS for Engineering, Marketing, and Accounting on different switches. 
![image](https://user-images.githubusercontent.com/113852568/230639077-9712ad0e-415e-4e3f-91f6-8d2d5bd68222.png)

***

# Useful commands
## VLANS on a switch
- Setting up VLANS is an easy task
- First click on your switch and go VLAN Database
- Next enter the VLAN number and name you want for the VLAN
- Then hit add
- For connecting VLANS to PCs, first find out which port the PC is connected to on the switch
- For this example, PC 1 is set to FastEthernet0/1, so click on it in the switch
- Then click on VLAN and selected the number you set for the VLAN
- Also ensure that it is set to access and not Trunk
![image](https://user-images.githubusercontent.com/113852568/230641124-8b0311d7-22c4-43ac-ba63-bf10ca496687.png)


## Why can't different VLANS talk to each other?
- Different VLANS can't talk to each other because they are made to isolate traffic and make sure only the same VLANs can talk to each other. 


## Access port and Trunk port
- Access ports are used to handle to one VLAN traffic, such as connecting a switch to a pc
- Trunk ports are used to handle multiple VLAN traffic, such as connecting a switch to a switch
***

# Any problems arise
There was only one issue involving the router connecting. When a router has native active, it stops the router from including VLAN tagging. Meaning that drops some of the VLAN traffic. This is one fix and example below simply just removes the native within the command. Make sure you include the IP address and subnet after too

![image](https://user-images.githubusercontent.com/113852568/231214524-4774d354-4938-45d2-8c2b-39aa3e4bea0b.png)
