# Hydra - description
Hydra is a command line tool used for brute force hacking as it can test a password file quickly against a target and display all passwords that work.

***
# How to use / commands

## Below is a screenshot used during [[Activity 4.1 - Exploiting cupcake]] and this will help breakdown what the command is doing

![image](https://github.com/user-attachments/assets/a93ad232-b2b1-475e-824c-9dbd0da5b076)

### -l

- This is your account you want to target, in our case its the user samwise

### -P

- Passes a file to hydra to test against the account

### IP address
- Very important to have as it won't know what to target without it!

### -t

- This is used to run another task, in our case we are running only 4 tasks per server. Or in other terms 4 test of possible passwords per cycle

### ssh
- Testing password cracking via ssh


***


## Below is a screenshot used during [[Lab 5.1 - Password Guessing]] and this will help breakdown what the command is doing

![image](https://github.com/user-attachments/assets/6f0bb344-fb4e-43f5-9cbc-9539b770bafa)

### http-get://(url here)
This is used for targeting web servers with logins and its very important to make sure you include the full path as if not it won't be able to test logins.

***
# Trouble shooting / tricks
By default, ssh is disabled in kali linux so trying to use it here will result in errors. Install kali-tweaks using `sudo apt install kali-tweaks` and then `kali-tweaks -h`. Use the arrow keys and space bar to naivage and enter Hardening Settings. Go down and check the SSH Client box. Then hit apply and go down to quit.