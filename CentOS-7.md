# Network editing
`nmtui`
- Use this in the actual box since it will likely crash or not work in ssh or putty


***


# Commands for creating and adding users to a group
`usermod -aG (group) (user)` 
- For adding a user to root, use the `wheel` group and then your user. Test this by signing into them and type `sudo -i`, you should be prompted to enter your password if it worked. 