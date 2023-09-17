# Lab description
In this lab, we set up Linux box and was able to use it within our Active Directory 
***
# Working notes 
The main goal of the lab is to set up our Linux box and tinker around with it both inside and outside the DHCP virtual machine. nmtui
***
# Tech terms
## head/tail
The head and tail command function very similar as they both read and display files to the console. With the head function reading the first X lines while the tail commands does the last X lines. This is usually used with text files. The code below has some user options as for `[file]` you type the name of the file you want to read. The `[option]` portion allows for some different options. `-n X` will allow you to select the number of lines you want to read from. `-c X` is similar to the one before hand but will only count the number of bytes. 

When using these commands, type in 
`head [option] [file]` or 
`tail [option] [file]`
## touch

## man

***
# Problems that occurred and how to fix them
### Reverting Snapshots
1. When you revert a snapshot, it resets the virtual machine to were it last saved.
2. When it is reverted, it also goes back to whatever connection you had. 
3. I spent a lot of time on WAN would I should have been on LAN...
4. Always double check your connect types!