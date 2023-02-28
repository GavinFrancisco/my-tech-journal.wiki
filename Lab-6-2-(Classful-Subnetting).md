# What did we do in this assignment? 
In this lab, we set up multiple networks and allowed them to talk to each other. (PICTURE BELOW)
![image](https://user-images.githubusercontent.com/113852568/221927409-66087b5c-8662-4772-b3a6-291d6c6c600a.png)
***
# Useful commands
## When Allowing a router to communicate to each other, There is a few steps you must do.
- Using a ISR4331 router, go into physical and place a NIM-2T module into the router.
- Then Make sure the router is on. Do this for how ever many routers you have.
- After that, you should have new ports called serial 0/1/0 and 0/1/1
- Select a Serial DCE wire (should look like a red lightning bolt with a timer)
- Connect this to two routers selecting serial 0/1/0 on both (preferably)
- Assign them both IPs and subnet masks in the tab
- Now go into RIP on the same tab and type in your lowest address on the network
- Now the routers should be able to ping each other



***
# Any problems arise or difficulties?
For some reason, when sending PDU to computes on different networks, sometimes they will just fail. You can have anything work and be connected correctly, yet sometimes it will just fail. There is not a solution on this issue other than just retrying it. 
![image](https://user-images.githubusercontent.com/113852568/221932988-aaa93354-928f-495c-b679-081ad01d2e22.png)
