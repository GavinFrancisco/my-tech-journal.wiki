# Network editing
`nmtui`
- Use this in the actual box since it will likely crash or not work in ssh or putty

***

# Firewall in the system
`firewall-cmd --permanent --add-port=X` or `--add-service=X`
- Replace the x with either the port or service you wanna add to the firewall

`firewall-cmd --reload`
- Use this command after doing any command to reload and set your new rules for the firewall. 

***

# Commands for creating and adding users to a group
`usermod -aG (group) (user)` 
- For adding a user to root, use the `wheel` group and then your user. Test this by signing into them and type `sudo -i`, you should be prompted to enter your password if it worked. 