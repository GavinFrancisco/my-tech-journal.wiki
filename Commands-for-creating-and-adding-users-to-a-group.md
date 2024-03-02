# Commands for creating a user and setting a user's password
- Creating and setting the password for the new user

`useradd (name)`
`passwrd (username created)`


***
# adding user to a group
`usermod -aG (group) (user)` 
- For adding a user to root, use the `wheel` group and then your user. Test this by signing into them and type `sudo -i`, you should be prompted to enter your password if it worked. 