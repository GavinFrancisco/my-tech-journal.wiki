# searchsploit - description
searchsploit is basically a pocket version of the [Exploit-db](https://www.exploit-db.com/) in command line as it allows you to search across millions of exploits across all versions. 

***
# How to use / commands

Below is a test command showing all exploits against Linux Kernal version 2.6

![image](https://github.com/user-attachments/assets/0c63bcbc-89fc-444d-80b1-be2c532b62b2)

![image](https://github.com/user-attachments/assets/3a381e99-7b66-4aa3-80b4-6c25212d4925)

To get the download link, search the command with `-m`. Then use wget and the link

***
# Trouble shooting / tricks
As a good piece of advice, try not to be too specific when search as many of these exploits work on multiple version. So if you are running kernal 2.6.32 and you search for it, you may get little to no respones as most go accross multiple versions like 2.6.22 - 2.6.37 , so they won't display since its looking for that 32 which isn't displayed.