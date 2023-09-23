# Why this important
This is a very important step to due to ensure security as root is a default account created with the highest privileges. This gives hackers the ability to try and break into your Linux since they know already your login.

***

## Steps
1. Start by logging to your personal account.
2. type `sudo -i` to gain root privileges
3. For the next step you can user either `nano` or `vi` as both are text editors.
4. type in `nano /etc/ssh/sshd_config`. You should get something similar to this

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/e1432446-134b-489e-afe5-97d797fcab1f)


5. Scroll down into you see a section called (# Authentication)
6. There is two things you need to do here.
> * Where is says #PermitRootLogin yes, change the yes to no
> * Then hit enter and create a new line. In this line type "Allowusers X" where X is the name of your account
7. It should look like this once it is finished

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/01173e03-f69b-4324-8f7c-65807c912053)

8. Now save and exit the file
9. Restart the file next by typing the command `systemctl restart sshd`
10. Now you should have successfully secured ssh

# Testing
You should never just assume something works because you did it, it is very important for security to make sure everything works are it should. 

## Steps
1. Open up your ad01 system and login in.
2. Next open up powershell and type the command `ssh root@dhcp01-gavin`
3. Even though it still asks you for a password, it should always boot you like the picture below

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/e2e20400-1119-43c5-8957-d42da9de80a4)

4. Go back into your dhcp01 and give yourself root privileges
5. Now type the command `cat /var/log/secure | grep "not met"`
6. This will show you unsuccessful logins use to the us disabling the root login.

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/c4b4e574-3af7-46dc-a392-19d7b29893ad)
