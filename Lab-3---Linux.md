# Lab description
In this lab, we set up a Linux box and were able to use it within our Active Directory 
***
# Working notes 
The main goal of the lab is to set up our Linux box and tinker around with it both inside and outside the DHCP virtual machine. 'nmtui' is an extremely helpful command that allows you to change and edit all aspects of your network along with your host name. Then went into adding it to the active directory so I could ping it on another virtual machine which was simply just adding its IP to a new host. Once that is completed, in the active directory you can access your Linux box by opening Powershell and typing the command `shh gavin@dhcp01-gavin`. This entered us into the Linux box in which we played around with some commands. 
***
# Tech terms
## head/tail
The head and tail command functions are very similar as they both read and display files to the console. The head function reads the first X lines while the tail commands do the last X lines. This is usually used with text files. The code below has some user options for `[file]` you type the name of the file you want to read. The `[option]` portion allows for some different options. `-n X` will allow you to select the number of lines you want to read from. `-c X` is similar to the one beforehand but will only count the number of bytes. 

When using these commands, type in 
`head [option] [file]` or 
`tail [option] [file]`
## touch
The touch command is used to change or modify a timestamp on a file. This command may be basic but it is useful as it can be used to create a blank file which can be filed later on. Using `touch -c [filename]` checks to see if there is a file already under the name, if not there it is created and saved to the drive. 

[More information here](https://www.ibm.com/docs/pl/aix/7.1?topic=t-touch-command)
## man
The man command is a manual for all Linux commands, allowing you to access or learn commands at any point. Man functions with three possible prompts [`man [option] [selection] [command name]`]. For example: when you type the command `man -f sleep` you will be greeted with 2 different options. You may then choose to type `man 3 sleep` which will you tell more information about the sleep command with the number 3.

[More information here](https://phoenixnap.com/kb/linux-man)
***
# Problems that occurred and how to fix them
### Reverting Snapshots
1. When you revert a snapshot, it resets the virtual machine to where it was last saved.
2. When it is reverted, it also goes back to whatever connection you had. 
3. I spent a lot of time on WAN when I should have been on LAN...
4. Always double-check your connect types!