# Lab Description
In this lab, we set up SNMP Daemon on multiple systems and used it across multiple Virtual Machines
***

# Working Notes

## Preset up
For starters, we have two new virtual machines to play with. [[web01 - Web server]] and [[nmon01]], for now we only need to set up web01 with the basics so it can talk across the network. Once we do a couple tests we can move on to the first actual part of the lab, setting up SNMP Daemon

## SNMP DAEMON
Log onto wks01 to access pfsense, then sign in. Now click on the three bars to create a drop down menu and select services, then scroll down till you see SNMP. Once here we simply need to enable it, set the system location and contact, the community string, and lastly setting the interface binding to LAN.

<p>
  <img width="430" height="300" src="https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/ce476460-3fee-4370-9099-0391ca787eee">
  <img width="430" height="300" src="https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/969ba2f2-b8d6-4640-8013-868dbec81f38">
</p>

Lastly, just restart SNMP by hitting the red refresh on the upper right side of the page. 

<p>
  <img width="100" height="50" src="https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/4757359b-0320-4109-b23a-e77f0523faef">
  <img width="400" height="50" src="https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/45d370c3-176c-4ec7-9383-5bddd510d328">
</p>

## Setting up Nmon
There are a lot of steps to setting up [[nmon01]] that we need to go over first. We need to to edit its connections via `nmtui` and set those proper connections. Now using the [[Securing SSH on Linux]], we can disable the root login on ssh for some protection. Lastly we install PUTTY on [[mgmt01 - Management]] so we can remotely access the box. 

## SNMP use
Now using PUTTY, we can remote into both nmon and web01 and install SNMP using the command `sudo yum install net-snmp-utils net-snmp`. 
<p align = "center">
  <img src = "https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/88f9b8d8-3b80-4aee-a3ed-5619258249f4">
</p>
Once we can use it on nmon, we head over to web01 (in PUTTY of course) and change our snmpd.conf file. Simply create a backup of the original file and then recreate it with a blank one under the same name, now copy the picture below into that new file. 

<p align = "center">
  <img src = "https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/5414a1ab-0023-421d-874a-9ecde26221bd">
</p>

Now with this possible, restart the snmp.conf file and go back into nmon, you should be able to run an nslookup against web01 and get a response. Then run `snmpwalk -Os -c SYS265 -v2c web01-gavin system` and see the command running successfully. 

<p align = "center">
  <img src = "https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/fd67ca74-c8d6-4f4a-ae06-b5d337085de9">
</p>

## SNMP on AD01 (technically mgmt01)
Now we need to set up SNMP on our other boxes this time through the use of server manager. This is simple as we go into 
1. manage -> add roles and features -> select ad01 -> features -> SNMP Service and SNMP WMI Provider
2. manage -> add roles and features -> select mgmt01 -> features -> SNMP Service and SNMP WMI Provider

Now that this we done, we need to focus on the next step of "fixing" some firewall rules so we can connect remotely to our AD01 server. Do this by writing the command `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True` Now if we go back to Server manager -> All servers -> Right click on AD01 -> Computer Management 

Now in Computer manager, go to Services and Applications -> Services -> SNMP Service -> right click to get to properties and then security then make the change below. Then restart it

<p align = "center">
  <img src = "https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/199d08ac-f13c-4c1d-8cfb-a9e81266b8cf">
</p>


## TCP dump
Now that we have everything set up, we can use `tcpdump` to show network dumping. Do this by first SSHing into web01 and run the command `sudo tcpdump -i ens192 port 161 -c10 -AAA` now also SSH into nmon and run an snmpwalk against web01, you should then be able to see the packets that get dumped during the snmpwalk

<p align = "center">
  <img src = "https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/2f511afc-c831-470d-8e36-abf521a9f93f">
</p>


***

# Tech Terms

_TCPdump_ 
- Tcpdump is a great way to monitor traffic across a network and it is a great way to troubleshoot issues when and even before they arise. The best part is that you can monitor the traffic on specific ports, IP addresses, and even certain protocols. As seen in this lab, it allows us to monitor and inspect the packets being sent. Right now this command would be useful in my up-and-coming group project as monitoring where issues are and making sure everything is sent right is always an important step in the cyber world. 

[Source for TCPdump](https://www.knowledgehut.com/blog/security/tcpdump#how-tcpdump-works-in-cyber-security?%C2%A0)

_SNMP_
- A simple network management protocol or SNMP is similar in the functionality of TCPdump as it is another important way to monitor traffic over your network. The nice thing about SNMP is that it can function using different commands so it can monitor if a network is using too much data and it can request and send out certain variables you are looking for. Using it with TCPdump is a good combo for making sure everything in your network is running smoothly and allows you to see any problems as they arise. 

[Source for SNMP](https://www.thousandeyes.com/learning/techtorials/snmp-simple-network-management-protocol#:~:text=Simple%20Network%20Management%20Protocol%20(SNMP,devices%20in%20Internet%20Protocol%20networks.))

_SSH vs PUTTY_
- A lot of times (and especially during this lab), I question whether I should PUTTY or SSH into another virtual machine. A lot of the time they seem rather similar with PUTTY having a more graphical interface than SSH but SSH allows you to create keys and use them instead of logging in every time. Doing some research, it does appear that both are very similar in cause but have just a few differences that might make their users sway towards one or another. PUTTY is much more user-friendly and made for beginners, as its got a nice little interface and does a lot of the connecting for you instead of having to type the long command every time. SSH however open-source and gives the user tons more creativity and flexibility when doing anything, however, SSH is more going to be used by people who have a lot of experience in the command line. For now, I would stick to PUTTY as I am not a cyber tech genius yet, but I am sure one day I will start using SSH more. 

[Source for SSH vs PUTTY](https://stackshare.io/stackups/openssh-vs-putty)
***

# Problems and Solutions

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/2ee03540-e1ee-4a54-add4-e40653b4994e)
- This error to me is a little strange and I can't say I have a 100% solution fix. I believe two issues happened that caused this error to occur.
## Troubleshooting done: 
- For starters, it is almost impossible to tell apart a lowercase l and 1 in centos7... So switching between the two and testing it proved to be little but helpful, I believe it is a 1, not an l. 
- Next, I kept looking for a spelling error and eventually did find one which I believe was the cause of my error. 
## Solution/fix/workaround:
- First: In my /etc/snmp/snmpd.conf file, there was a spelling error of include instead of included
- Second: Instead of restarting my service, I kept reenabling it and starting it, effectively doing nothing and still giving me the same issue. 