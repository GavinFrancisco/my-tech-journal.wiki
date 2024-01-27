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

Now we move on to our [[mgmt01 - Management]] in which is very similar to setting up wks01, just setting the proper IPs and then setting our new IP for our DNS server instead of our firewall IP. (NOTE YOU JUST DISABLE FIREWALL IN ORDER TO REVICE OUTSIDE PINGS) .Once this is complete (and pings where sent between ad01 and mgmt), we then sign out and sign into our Administrator on AD to allow us to set up some server rules. We allow for file sharing and create a reverse record server for our PTR records. lastly I created two accounts called gavin.francisco and gavin.francisco-adm (giving it admin privileges hence the -adm). Now we can sign out and into our gavin.francisco-adm for some of our last setup.

## Step three: Creating and joining the domain
For starters, remember at around midnight on Friday that you need to disable firewall rules... so do that first on wks01. Now it should be able to talk on our network. Once that is good, you need to change your DNS off the firewall IP and move it to the AD01 IP. Once this setup, you can now join the domain through a similar process of changing the name of the computer. If it works, you should see a screen like the one below. 

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/67e2052a-89db-42a0-aab0-1b2ef7e6588a)

***

# Tech Terms

***

# Problems and Solutions
- Two systems can not be logged into by the same account at the same time. For example the Administrator account can not be logged into on mgmt if you are already signed in on ad01. It will keep telling you an incorrect password even if you are correctly using it, it must not be logged in to use it. 

- Remember to disable firewall rules on wks01-gavin and mgmt-gavin so you can revice outside traffic aka pings. 