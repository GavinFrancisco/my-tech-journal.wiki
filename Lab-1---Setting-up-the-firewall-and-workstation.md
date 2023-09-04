# Lab description
This lab had us setting up our firewall and virtual machines by correctly setting their IPs to the local area network. 
***

# Working notes 
This lab was very informative and helpful when learning how to set up systems however it did bring along a lot of challenges that certainly tested my abilities. Starting off I had to add a second network card to my firewall due to it not coming preinstalled. Being a simple fix as in the setting menu it allows you to add a new device which allowed me to continue on with the lab. After verifying the MAC addresses matched up next was setting the IP addresses. This part gave me a lot of trouble as even mistyping one number would end up messing the entire lab up. One step going forward for me is to always double-check that all my information is correct from IPs to upstream gateways. 

Configuring the workstation was a lot easier and only required me to revert to a snapshot once. Part two started off by creating a new administrative account for me to use so I could easily access all parts of the system. An important tip when adding a new account to administrators is the group is called administrators, not administrative. Next was setting up the IP, subnet, and default gateway which those steps can be found below in the problems section. Lastly was setting up the firewall GUI with a few simple and quick steps, and our machine was successfully connected to the internet. 

***

# Tech terms
## Tracert


***
# Problems that occurred 
### Manually setting an IP on a workstation
1. Start by making sure you have administrative rights or the password
2. Go into your ethernet settings and click on change adapter options
3. Right-click on your ethernet and click on properties 
4. Then select the Internet Protocol Version 4 and hit properties

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/de2bc4eb-0813-44cc-b69e-908caeef8e24)

5. This will allow you to manually set up your IP, default gateway, subnet mask, and DNS server. 
