# What is this assignment?
- In this assignment we are instructed to run a selected few Nmap commands in our virtual desktop.

***

# What Commands did I use? 
[Feel Free to watch my video showing off the Nmap scans in "action"](https://www.youtube.com/watch?v=rzHLOBJHhOY)

### sudo nmap -sS 10.0.16.97
![image](https://user-images.githubusercontent.com/113852568/190923688-e9618143-7f7b-419c-827c-4027eb7718a1.png)

### sudo nmap -sT 10.0.16.97
![image](https://user-images.githubusercontent.com/113852568/190923716-e7567546-f2bc-4bdd-8995-73dce95157bc.png)

### sudo nmap -sV 10.0.16.97
![image](https://user-images.githubusercontent.com/113852568/190923739-7101bf65-d8c6-4027-bb59-44129350583b.png)

### sudo nmap -sA 10.0.16.97
![image](https://user-images.githubusercontent.com/113852568/190923793-05b04f04-9512-4166-a86c-f8b9c2895bd1.png)

***

# Any problems arise?
When I first started doing my Nmap scans, I noticed this error messages that I was getting.
![image](https://user-images.githubusercontent.com/113852568/190923890-5a4f323a-8e57-4b86-9296-d5a3d56683eb.png)
* Luckly this problem was a very simple fix as I just forgot to run my firewall, as without it I could not access the IP address and scan the ports.