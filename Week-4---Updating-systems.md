# What is this assignment? 
- In today's assignment we are updating our Kali-system with the latest packages. After installing all the packages we are instructed to change our password on our virtual machine. 
***
# What commands did I use?
### sudo apt update
  This command allows the user to scan for the latest packages from the database that are available for your operating system. As seen in the pictures below, there are over one thousand packages we need to download!

![image](https://user-images.githubusercontent.com/113852568/191284237-f54327a8-697d-4836-94c1-e1307360a8a4.png)
![image](https://user-images.githubusercontent.com/113852568/191284712-1e840c6f-6bcc-42e4-828b-676146231f35.png)

### sudo apt upgrade
  This command allows for the newest scanned packages to be downloaded and applied to the operating system, in our case Kali. In our picture below, we can see that some packages are automatically installed while also displaying what packages will be installed. 

![image](https://user-images.githubusercontent.com/113852568/191285895-ad2833c7-bc53-48c6-9797-182a67569482.png)

***
# Any problems arise?
  After finshing the sudo apt upgrade commmand I decided to run sudo apt update again to show that all my packages had been upgraded. However, upon scanning again I still had five packages left to update. 
  Once again running the sudo apt upgrade command, the packages remained un-updated. 

![image](https://user-images.githubusercontent.com/113852568/191307319-6cb13408-3984-48f6-8e97-5ec42b2ff9c8.png)
![image](https://user-images.githubusercontent.com/113852568/191307278-4a568d5b-5dae-49a6-81eb-1f88328b175b.png)

After running the command sudo apt autoremove I got rid of four out of the five packages.

![image](https://user-images.githubusercontent.com/113852568/191340835-3d3f6a27-3089-4515-997c-a58119f290cd.png)
