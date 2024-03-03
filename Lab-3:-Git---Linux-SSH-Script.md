# Lab Description
In this lab, we learned the power of GIT and the ability of using our repo in order to transfer multiple files across different systems. 
***

# Working Notes
This lab was a great intro on how to use GIT and start scripting. Even if there was a lot of research and headaches trying to troubleshoot, this lab was incredibly helpful. Throughout this lab, I ended up doing the later half out of order so I could wrap my head around the importance of transferring scripts and how they work. What's nice now is that I have a better understanding of how GIT works and now I see the importance of writing scripts.

## Part 1 - The Git setup
Git as mentioned before is probably one of the best tools for a cyber major or any tech major as transferring files and taking notes as been my savior for so many assignments this year. Let's talk about setting up Git on our two machines, [[web01 - Web Server]] and [[docker01]]. The installation is just as simple as `yum install git`. Now we need to take our [code](https://github.com/GavinFrancisco/my-tech-journal) section of the Github Repository and get it into docker01. We do this by cloning our GitHub with the command `git clone (link to Github)`. For example, mine would be `git clone https://github.com/GavinFrancisco/my-tech-journal`. Do note that you will need to sign in, this will require you to create a token login instead of using your regular password, see the Problems and Solutions below for how to do this. 

Now that we actually have a clone of our Repository, we can start adding, committing, and pushing our code out to our wiki. 


## Part 2 - The scripting
_The scripting_ almost sounds like a horror movie... Anyways, 
***

# Tech Terms

_git_
- Git is an incredible source for creating, sending, and storing code and notes. This is very helpful when transferring code between sources. As seen in this lab, it allowed us to trade files and even share scripts that allowed us to create users with key logins. 
- 

_ssh and keys_
- NEVER POST YOUR PRIVATE KEY!
- 

***

# Problems and Solutions
- Github does not take passwords anymore and now you must create Tokens to use as the password. Do note that once you create the token, you can never see it again once you leave or refresh the page!!!
[Link for creating tokens](https://dev.to/shafia/support-for-password-authentication-was-removed-please-use-a-personal-access-token-instead-4nbk)
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/c8a1f98c-21a7-4be4-9b69-6a57cfa33988)

- Sometimes Git won't let you push updates even if you are just updating users like usernames or emails, which is rather annoying but luckily we can force a push by using `git push --force`

- Be mindful that you can push files under an unknown user. Ensure you have your `git config user.email` and `git config user.name` set correctly in order to prevent this.

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/c538ce5d-ebe4-4a3f-841b-58c1d3bb8feb)

