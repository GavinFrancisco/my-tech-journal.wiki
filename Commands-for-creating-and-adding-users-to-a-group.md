# Commands for creating and adding users to a group
- Creating and setting the password for the new user
`useradd (name)`
`passwrd (username created)`

`usermod -aG (group) (user)` 
- For adding a user to root, use the `wheel` group and then your user. Test this by signing into them and type `sudo -i`, you should be prompted to enter your password if it worked. 