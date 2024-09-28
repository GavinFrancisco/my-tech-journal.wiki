# Lab description
In this lab, we started our first attempt at password cracking using tools like [[cewl]], [[rsmangler]], and [[hydra]]
***
# Working notes
As mentioned above, we are targeting a system where we need to pull information off their website in order to build passwords to use against the machines. Using [[cewl]] we can pull off keywords from their website as all their passwords include mangled versions of keywords found within their pages. Now that [[cewl]] has pulled all the keywords, we can use [[rsmangler]] to then mangle them in thousands of different versions as ways to test their passwords. Running a [[dirb]] command allows to see all possibly hidden web pages within the website and as we can see, the admin page was hidden away. This will be one of the two targets for this lab.

![image](https://github.com/user-attachments/assets/3ce28e73-5472-4348-86ad-2f8081172069)



Although this will take time as there is not guarantee that our first couple picks will work so you will have to go back and pick new keywords to then scramble and test. We targeting both their website login and Linux login, below is the results.

## Targeting web server login
This was the faster out of the two as most of the time it would take anywhere from 5-10 minutes. Although there is testing of a couple thousand different passwords, I still ended up needing to redo the passwords 3-4 times till I got all four accounts as seen below.

![image](https://github.com/user-attachments/assets/0916e754-c206-4bd6-92f3-4da5d22d8244)

## Targeting SSH login
This part took around an hour per test, per user as you can see from the photo below. Sometimes it would be quicker but unfortunately this was the longer of the two parts. This didn't take as many tests as before did as it only took around 2 attempts with each user.

![image](https://github.com/user-attachments/assets/ad0c63b2-47ce-4973-92c6-6e9ca5b76d17)

***
# Trouble shooting / problem solving