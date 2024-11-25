# msfconsole - description

msfconsole or better known as metasploit is a tool used in order for ethical hacking testing like pen testing, discovering vulnerabilities, and training those new to ethical hacking.

***
# How to use / commands

### msfconsole
- Allows you to access metasploit 

### search 
- While in msfconsole, you can search exploits by typing `search` and then the target. For example, I used `search phpmyadmin` in the picture below

![image](https://github.com/user-attachments/assets/b494f6e0-bf86-4332-bdf3-0ee483e99772)

### use/info
- After you search, all the exploits will be shown and given a number. We can then use `info` then their number in order to get some details on it. Then if we want to use it, simply type `use` then the number.

### options
- Now that we selected our exploit, we need to give it details in order to know who/what to attack. simply type `options` to display all the options needed for it to run successfully. Do note, you usually only need 3-4 fields filled out such as target IP and login information. Follow this format in order to set variables correctly. `set [option name] [input]` also seen below. You can also run `options` again in order to see if they are successfully set. 

![image](https://github.com/user-attachments/assets/7d1f484b-737f-4496-91c3-cc69c006826e)

***
# Trouble shooting / tricks

An important tip is to not close out of a job while its happening, wait for the exploit to complete or fail as if you CTRL Z out, the job will run forever causing you to not be able to use the same port. 

![image](https://github.com/user-attachments/assets/52554098-5a39-4618-ae9e-c117bf033950)

There is a work around however as you just need to kill the connection. Do this by first figuring out the connection PID using `lsof -i :[port number]` to show the active job as seen below.

![image](https://github.com/user-attachments/assets/09cb7d63-083f-443c-b0f8-68078f220f70)

Now run `kill -9 [PID number]` and you'll see its gone! Now you can rerun the job and connect successfully.

![image](https://github.com/user-attachments/assets/4981ad8f-2ce8-4623-8395-ed0deef21b10)