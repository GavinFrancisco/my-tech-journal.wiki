# What is this assignment?
- In this assignment we are tasked on on obtaining a shell on our remote computer 
***

# What were the commands used? Part 1
- We start off this assignment by downloading nmap allowing our systems to ping each other 

- After this my teammate became Eve (attack) and I became Alice (victim). In the picture below I run the command `ncat -l 8001 -e cmd.exe -v` which switches my port to 8001. Then Eve runs the command `nact 10.0.16.138 8001` which allows access to my computer and all my files. During this a prompt is given saying " Microsoft Windows [Version 6.1.7601] Copyright (c) 2018Microsoft Corporation.  All rights reserved. " on Alice's command prompt. Then Alice runs the command `c:\Program Files\Nmap` giving access full access to my computer. Alice then runs `ipconfig\all` which dispalys the IP address of the windows system.

## Eve's POV
![image](https://user-images.githubusercontent.com/113852568/193849512-2bc7dcf8-6cba-44aa-8c21-0ca29eaa9522.png)
![image](https://user-images.githubusercontent.com/113852568/193851167-4a4b7b92-1c9a-4dfe-a312-36308887aeb3.png)

## Alice's POV
![image](https://user-images.githubusercontent.com/113852568/193847675-30e0cc34-471b-477c-9fd7-c7c12e41e96c.png)
***

# What were the commands used? Part 2


***


# What went wrong?
