# What did we do in this assignment? 
In this lab, we set up WLAN with three laptops and a web server.

![image](https://user-images.githubusercontent.com/113852568/232087479-e2008c5d-8f41-4cda-85ed-166bd097edc1.png)
***
# Useful commands
# _How to set up a WLAN_
## Router set up
- For starters place down a wireless router
- Turn it on and go into the GUI tab
- Go into setup and set the connection type to Static IP
- Then fill out the information below. (You will likely use another router to be the default gateway)

![image](https://user-images.githubusercontent.com/113852568/232088689-b1c6eae5-25c5-40c9-b625-81cdc12f7a7b.png)

## Now scroll down to Network Setup
- Set the router's IP and the subnet
- Then select the maximum number of users and the starting IP

![image](https://user-images.githubusercontent.com/113852568/232090024-3bc88a49-d214-4fa6-9966-25d9c8ba184e.png)

- Then scroll to the bottom and click save settings

## Wireless tab
- Go into the wireless tab inside the GUI tab, should be next to setup
- Set the Network Mode to Wireless-N Only
- Then set the network name in the Network Name

![image](https://user-images.githubusercontent.com/113852568/232091296-3503c208-73b3-436c-93a1-231836122ec1.png)

- Then scroll to the bottom and click save settings


## Wireless Security 
- In the Wireless tab, click on Wireless Security (Should be under the Security Tab)
- Set Security mode to WPA2 Personal
- Then set a passphrase 
- Then scroll to the bottom and click save settings


# _Computer setup_
- Click on a computer / laptop and go into the desktop tab
- Click on PC Wireless
- Go into Profiles and click on New

![image](https://user-images.githubusercontent.com/113852568/232092561-5e6bdf8b-05c1-43bd-9297-139b64c2a79d.png)

- Enter the name of the network (This can be anything, doesn't need to the network name)
- Click advanced setup, keep infrastructure mode on and enter of the actual name of the network you set up earlier. 
- Click next
- For this lab you can keep the DHCP on since it will automatically set up everything for the computer. 
- For security, keep it the same as you used for the router (We used WPA2-Personal)
- Now enter the passphrase you set on your router
- Then you should see this screen

![image](https://user-images.githubusercontent.com/113852568/232093862-3cb63434-0793-477c-a06a-cfccceecf3a0.png)

- Hit save
- Now you should be able to connect to your router

![image](https://user-images.githubusercontent.com/113852568/232094088-c1107296-0d0b-45f7-97fb-306791d4b6b2.png)


***
# Any problems arise
## Tips
- Make sure your adapter is active or you won't be able to connect to the network
- In this lab, we were required to try and connect to the webserver. When doing this, make sure you go into Web Browser and type the web server's IP. Since Cisco doesn't allow for internet access

![image](https://user-images.githubusercontent.com/113852568/232096322-51446e15-ac20-4db0-bf2c-1910da5b96a1.png)

