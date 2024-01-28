# Lab Description
In this lab, we focused on the setup of Virtual Machines as we got new boxes and a whole new network to set up again.
***

# Working Notes
## Step one: The firewall and wks01
When creating your network again, it's important to start off in steps, mainly starting with basics and then moving into more complicated topics. For instance, we start off by getting internet connection and giving the virtual machines IPs and connections. 

So with our [[Fw01 - Firewall]] turned on and set with correct connections on both WAN and LAN, we move to [[wks01 - Work station one]] and then give its proper settings. Now that it's set up correct, we can move on to setting up pfSense on wks01 by typing in our firewall IP to connect to its pfsense. After a few simple clicks, we now have internet access. 

<p align="center">
  <img width="460" height="300" src="https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/7fe3c841-e59e-4a15-82d9-f07f78773ce3">
</p>

## Step two: Configuring AD and Mgmt
Our [[AD01 - Active directory]] has been changed a bit and only functions by command line. Use the `sconfig` command to enter IP configuration and since it's command line only, we need to install our forest manually. Enter in PowerShell with the `powershell` command, now type `Install-WindowsFeature AD-Domain-Services -IncludemanagementTools`. This gives us Active Directory powers! So now we can install our forest using `Install-ADDSForest -DomainName "your domain name here"`(Note you do not need the "" marks). After a few seconds of downloading, it should reset and now our forest has been created. 

Now we move on to our [[mgmt01 - Management]] in which is very similar to setting up wks01, just setting the proper IPs and then setting our new IP for our DNS server instead of our firewall IP. (NOTE YOU JUST DISABLE FIREWALL IN ORDER TO REVICE OUTSIDE PINGS) .Once this is complete (and pings were sent between ad01 and mgmt), we then sign out and sign into our Administrator on AD to allow us to set up some server rules. We allow for file sharing and create a reverse record server for our PTR records. lastly, I created two accounts called gavin.francisco and gavin.francisco-adm (giving it admin privileges hence the -adm). Now we can sign out and into our gavin.francisco-adm for some of our last setup.

## Step three: Creating and joining the domain
For starters, remember at around midnight on Friday that you need to disable firewall rules... so do that first on wks01. Now it should be able to talk on our network. Once that is good, you need to change your DNS off the firewall IP and move it to the AD01 IP. Once this is set up, you can now join the domain through a similar process of changing the name of the computer. If it works, you should see a screen like the one below. 

<p align="center">
  <img width="460" height="300" src="https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/67e2052a-89db-42a0-aab0-1b2ef7e6588a">
</p>


***

# Tech Terms
_PTR records_
- PTR records function as the opposite of A records, living in the reverse lookup zone of our AD server, but are they actually needed? One of their main functions is usually in mail servers to verify that emails are coming from their proper sources. This allows us to revive emails and also send them out, however, if we did not have a PTR record the mail would constantly get blocked or pushed into spam. So while technically PTR records are not needed, their functionality is important enough to keep them as getting your important emails blocked would be a headache to anyone. 

[Source for PTR records](https://learn.microsoft.com/en-us/connectivity-analyzer/ip-address-does-not-have-ptr-record-dns)

_GUI or CLI?_
- GUI (graphical user interface) or CLI (command line interface) is an interesting debate as both do the same job but function in different ways. GUI is more focused on making it easier for the user when it comes to creating the system and is more focused on beginners getting into system creation. CLI is technically better, as it uses fewer resources and allows users to have better control, however, you have just the command line to function off of. While both have their pros and cons, it's better off to use CLI as more control of the system is a much better idea rather than a pretty picture on the screen. (No offense to the beauty that is the command line)

[Source for GUI or CLI?](https://shardeum.org/blog/gui-vs-cli/#:~:text=In%20conclusion%2C%20CLI%20and%20GUI,less%20control%20over%20the%20system.)

_Upstream gateways_
- While it is hard to find an actual definition of what an upstream gateway is, we can build a rough definition of what a gateway is. A gateway being used in networking is a connection point that allows for traffic between two different networks to communicate, functioning similarly to a router. So in my educated guess, an upstream gateway would be a preferred gateway that is used, while you can have multiple gateways, this one would always take priority. 

[Source for Upstream gateways](https://www.techtarget.com/iotagenda/definition/gateway#:~:text=A%20gateway%20is%20a%20network,gateway%20prior%20to%20being%20routed.)
***

# Problems and Solutions
- The same account can not log into two systems at the same time. For example, the Administrator account can not be logged into on mgmt if you are already signed in on ad01. It will keep telling you an incorrect password even if you are correctly using it, it must not be logged in to use it. 

- Remember to disable firewall rules on wks01-gavin and mgmt-gavin so you can revice outside traffic aka pings. 