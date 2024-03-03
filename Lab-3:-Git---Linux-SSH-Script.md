# Lab Description
In this lab, we learned the power of GIT and the ability of using our repo in order to transfer multiple files across different systems. 
***

# Working Notes
This lab was a great intro on how to use GIT and start scripting. Even if there was a lot of research and headaches trying to troubleshoot, this lab was incredibly helpful. Throughout this lab, I ended up doing the later half out of order so I could wrap my head around the importance of transferring scripts and how they work. What's nice now is that I have a better understanding of how GIT works and now I see the importance of writing scripts.

## Part 1 - The Git setup
Git as mentioned before is probably one of the best tools for a cyber major or any tech major as transferring files and taking notes as been my savior for so many assignments this year. Let's talk about setting up Git on our two machines, [[web01 - Web Server]] and [[docker01]]. The installation is just as simple as `yum install git`. Now we need to take our [code](https://github.com/GavinFrancisco/my-tech-journal) section of the Github Repository and get it into docker01. We do this by cloning our GitHub with the command `git clone (link to Github)`. For example, mine would be `git clone https://github.com/GavinFrancisco/my-tech-journal`. Do note that you will need to sign in, this will require you to create a token login instead of using your regular password, see the Problems and Solutions below for how to do this. 

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/23510dc9-290e-4875-923e-759667733f01)

Now that we actually have a clone of our Repository, we can start adding, committing, and pushing our code out to our wiki. Below is some basic commands

### add
- You must do this as the first step when going to send files back to your directory. This creates a tree (not literal) of all the new files created in the directory of your repository. We used `git add .` as it just creates our tree without anything special. 

### commit
- Commenting is not always needed but is heavily encouraged. We do this by `git commit -m "Message here"` where the -m is the actual message we wanna leave. 

### naming users and emails
- This is a weirdly important command as if you go down to the Problems and Solutions section, you will that it can define the users as root or unknown. We can fix this by defining usernames and emails with the commands `git config user.email (email)` and `git config user.name (name)`. From my experience, you will need to do this for every new directory created, so before you push the files out ensure they are under the right settings. 

### push
- This is the final step before you send everything new added to your clone. This will check the directory created for the clone (in this case my-tech-journal) and transfer everything new over into GitHub. Do this by running "git push". Do mind that Git might be funky, so you can always `--force` to the end of it

### pull
- Now that there is actual content in your directory, if you follow the steps above on creating a clone of your repository, you can take all the new files and copy them into the directory. Do this will the `git pull`, once again it will ask you for the username and password, do remember to use a token instead of your actual password. 

For more advanced commands, please visit the git man page [here](https://git-scm.com/docs/git)

Now that we are done with some of the basic commands with Git, we can move onto the fun part... _The scripting_

## Part 2 - The scripting
_The scripting_ almost sounds like a horror movie... Anyways, scripting is the weird line between coding and not coding, it's like coding but more commanding rather than anything. Besides that, scripting is a very helpful tool and really nice for troubleshooting by showing line by line what went wrong and why. In my case, we needed to create a user that could only log in using RSA keys, my main issue was getting the pathing correct, so when it displayed that the error was an unknown or not found file, it led me to think more that it couldn't access the file from the directory I was in. 

What's nice too is that this lab reached us about how to use variables and parameters. 

### Variables
- In the simplest terms, it just holds a piece of data and whenever you call it, it replaces it with the data being held. For example, in the [secure-ssh.sh](https://github.com/GavinFrancisco/my-tech-journal/blob/main/SYS265/linux/centos7/secure-ssh.sh) file, I use a variable called $1 which will take data given to it and store it as $1. 

### Parameters
- Similar to coding, this is anything passed to the script that usually gets saved as a variable. In my secure-ssh.sh file above, The $1 is both a variable and parameter, as when you run the file (for example: ./secure-ssh.sh gavintest1) we pass gavintest1 as the parameter and it gets stored into $1 as a variable. So when $1 is called, it is really just saying gavintest1


## What does this [script](https://github.com/GavinFrancisco/my-tech-journal/blob/main/SYS265/linux/centos7/secure-ssh.sh) do?
The example we will be talking about is creating a user without needing a password to login. We do this by first creating an RSA key pair, meaning we get a private and public key. Word of advice, DON'T SHARE YOUR PRIVATE KEY. We will `git push` our public key over to our repository from web01 so docker01 can use it. Then `git pull` so that we can use the key within our directory. Now that we have access to the public key, let's go line by line and talk about what each line is really doing.

### Line 1
- We accept whatever parameter was put in and created a new user with a home directory and creating their shell in bin/bash

### Line 2
- Now it creates a new directory in our user's home directory called ".ssh"

### Line 3
- Once the directory is created, it then pulls our public key and places it into a folder called "authortized_keys", this will be created as it does not exist till the file is ran

### Line 4 + 5
- Now we need to give our new passwordless user the ability to read and access the keys using `chmod`. This gives it full access (Read, write, execute) to the /.ssh directory with `chmod 700`, and Almost full access (read and write) to the /authorized_keys directory with the `chmod 600` command. 

### Line 6
- Last but not lease, we transfer ownership over to the new user with the `-R` in the `chmod` command.

Now we can test our user and as seen below, gavintest6 as logged in without the need of a password.

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/a11f67bd-f40f-4c10-977c-6614327a7cbb)

***

# Problems and Solutions
- Github does not take passwords anymore and now you must create Tokens to use as the password. Do note that once you create the token, you can never see it again once you leave or refresh the page!!!
[Link for creating tokens](https://dev.to/shafia/support-for-password-authentication-was-removed-please-use-a-personal-access-token-instead-4nbk)
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/c8a1f98c-21a7-4be4-9b69-6a57cfa33988)

- Sometimes Git won't let you push updates even if you are just updating users like usernames or emails, which is rather annoying but luckily we can force a push by using `git push --force`

- Be mindful that you can push files under an unknown user. Ensure you have your `git config user.email` and `git config user.name` set correctly in order to prevent this.

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/c538ce5d-ebe4-4a3f-841b-58c1d3bb8feb)

