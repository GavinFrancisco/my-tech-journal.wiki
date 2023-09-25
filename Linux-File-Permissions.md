# Why is this important?
Creating file permissions and groups is an important piece of security as you should not allow anyone and everyone to see nonetheless access all your important files. 
***
# Getting started
_Assume that X is a value you set like the name of a user or group_

For starters, Add your users if they are not already using `useradd (X)` and set their password with `passwd (X)`. Next, you should create a group using the `groupadd (X)` and add those users to the group using `usermod -aG (group) (user)`. Once adding users to their groups, create the directory for the group using `mkdir (group)`. The last step is allowing the group members into the directories. Do this by using the command `chgrp (name of group) /(directory)`. Run the `ls -ld /(directory)` command and you should see the second tag has changed to the group you created earlier. 

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/d1dcce2c-6beb-442f-9444-7591c99508c6)

Now that your users are in their respective groups, you need to edit the permissions of the directory. Before continuing, make sure you understand how to set and edit RWX permissions for all groups, if not, refer to the useful information portion. For the directory, type the command `chmod (Permission you want to set) /(directory)`. Now double-check and see if your code was successful by running `ls -ls /(directory)`. 


Files are also something that should not always be accessible to all users. For starters, type `cd (groupname)`. That should put you into the directory of the group you want. Similar to directories, you can set who can RWX on them. Using a similar command, type `chgrp (group name) (file name)`. Run the command `ls -l /(groupname)/(filename)`, You should be able to see the permissions updated.

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/11943466-6402-42e1-b9e2-ac29b1c57553)


***

# Useful Information
## RWX
RWX stands for Read, Write, and Execute which can cause a huge headache with security. These commands can be executed with either `ugo+rwx` / `ugo-rwx` or with numbers. It is better to use a command like this to set one set of permissions rather than them. If you are setting multiple permissions for multiple groups then using numbers is the better option.

RWX is used in binary readings with them adding up to 7 total. Each number has a set function and can be used in multiple ways. 
> R = 4
> W = 2
> X = 1
Use the command `chmod XXX (file name or directory)` where you set XXX to the numbers you want to give the permissions for each section. The first X is for the owner, the second is for the group, and the last is for everyone else. 

Example: Let us say I only want the owner to have full permission, the group to edit and read, and everyone else has no permissions. Using the command `chmod 760 (directory)` will set each permission correctly. Breaking it down you would have 7 for owner meaning you add the 4 + 2 + 1. For the group, you have 6 due to execute not being allowed so 4 + 2 = 6. Lastly, you have everyone else who has no permissions so 0. 

## Reading directories 

The image below is used above and this section is to give some more insight on each section. Looking at the dashes, to begin with, there is a "d" that starts it, this stands for directory. The next nine dashes are permissions, the first three are for the owner of the directory. The next three are for the group members and the last is for anyone else outside these two fields. 

Next, look at the names "root" and "marketing". The first word here (root) is the owner of the file. The next word (marketing) is the group within the directory or file. 

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/d1dcce2c-6beb-442f-9444-7591c99508c6)

***

# Useful Commands
_Some commands may be repeated as above_

* `useradd` creates a new user
* `passwd` to set password for accounts
* `ls /home` shows you all accounts on the system
* `id` displays information about the user, and can display what groups you are in
* `su - (username)` allows you to sign in to anyone
* `echo (user) > (file name)` redirects the output to a file
* `ls -l /` shows all directories 
* `ls -ld /(directory)/` displays directory information 
* `ls -ld /home/(username)` user directories