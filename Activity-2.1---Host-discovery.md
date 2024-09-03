# Class activity description
In this class activity, we started learning about host discovery using tools like [[nmap]], [[fping]], and ping

***
# Working Notes

As noted above, in this lab we are beginning with learning about telling if hosts are online and responsive. We do this with a few tools starting off with a simple ping command and examining it with [[wireshark]]

![image](https://github.com/user-attachments/assets/bc0f719f-aabc-4f95-b77d-9b8ee397e977)
 
Although this command is more or review, its still a good way of understanding traffic control and whats actually happening behind the scenes. Our next task is focused more on scripting using ping. We were tasked on pinging multiple systems in a single line, which wasn't too bad but definitely required a bit of googling to get it done. Below is my single line command and its out put

`for ip in $(seq 2 50); do ping -c 1 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 |  tr -d ":" | >> sweep.txt ; done`

![image](https://github.com/user-attachments/assets/7208230a-9340-4df8-8db9-0bf109fa3091)

Following this we went into [[fping]] which simplified this task as they have built in tools that can cause a multi line bash script to be done within a single line and present the same results as seen below.

`sudo fping -g 10.0.5.2 10.0.5.50 -a >> sweep2.txt`

Lastly we ended off using [[nmap]] and getting a text document to print the same thing as the previous commands have. As mentioned before, this really simlifies the task as its more built for this kind of network scanning. Below is the script!

`sudo nmap -sn -vv -n 10.0.5.2-50 -oG - | awk '/Up$/{print$2}' > sweep3.txt`


***
# Trouble shooting
No major problems were encountered other than trying to relearn how to create bash scripts  