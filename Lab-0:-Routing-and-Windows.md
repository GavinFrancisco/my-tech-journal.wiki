# Lab Description
In this lab, we focused on the set up of Virtual Machines as we got new boxes and a whole new network to set up again.
***

# Working Notes
## Step one: The firewall and wks01
When creating your network again, its important to start off in steps, mainly starting with basics and then moving into more complicated topics. For instance, we start off by getting internet connection and giving the virtual machines IPs and connections. 

So with our [[Fw01 - Firewall]] turned on and set with correct connections on both WAN and LAN, we move to [[wks01 - Work station one]] and then give its proper settings. Now that its set up correct, we can move on to setting up pfSense on wks01 by typing in our firewall IP to connect to its pfsense. After a few simple clicks, we now have internet access. 

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/7fe3c841-e59e-4a15-82d9-f07f78773ce3)

## Step two: Configuring AD and Mgmt
Our [[AD01 - Active directory]] has been changed a bit and only functions by command line. Use the `sconfig` command to enter IP configuration and since its command line only, we need to install our forest manually. Enter in powershell with the `powershell` command, now type `Install-WindowsFeature AD-Domain-Services -IncludemanagementTools`. This gives us Active Directory powers! So now we can install our forest using `Install-ADDSForest -DomainName "your domain name here"`(Note you do not need the "" marks). After a few seconds of downloading, it should reset and now our forest has been created. 

Now we move on to our [[mgmt01 - Management]]
- Disable firewall
## Step three: Creating and joining the domain
Disable firewall and also change DNS IP

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/67e2052a-89db-42a0-aab0-1b2ef7e6588a)

***

# Tech Terms

***

# Problems and Solutions