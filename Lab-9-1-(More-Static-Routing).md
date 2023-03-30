# What did we do in this assignment? 
In this lab, we learned about static routing and why you should not do it... at least with large networks.
![image](https://user-images.githubusercontent.com/113852568/228910781-1ff0c488-b833-4409-803b-ef806f162051.png)
***
# Useful commands
## How to static routes
(Note I am using the picture above as an example)
1. When using static routes, make sure all of your networks are connected and all working. 
2. MAKE SURE YOUR PORTS ARE TURNED ON
3. Click on your first router, go to config, then static
4. You should see this

![image](https://user-images.githubusercontent.com/113852568/228913869-43a4fd39-1ebb-4482-8c86-75c78d94348f.png)

5. What should I enter for each information?
  
Network - the network ID of where you want to connect to. For example: Network 2 has the network ID of 192.168.1.0
  
Mask - this is the subnet mask of the network. For example: Router 1 has the subnet mask of 255.255.255.0
  
Next Hop - next hop refers to the IP of the router you are connecting to. For example: Router 1 connects to router 2 with port ID of 192.168.3.2

6. Repeat steps for every network you want to connect to. Then repeat the instructions again for the other routers

***
# Any problems arise
## I can not stress this enough
Please turn on the ports... it only takes one click of a button to save hours of your life. On routers and on switches.
If this is not checked, then check it
![image](https://user-images.githubusercontent.com/113852568/228910619-2ed08a4c-ab49-4f68-bf10-c8ce6a811c52.png)
