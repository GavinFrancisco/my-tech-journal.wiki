# Class description
In this class activity, we focused on cracking hashed passwords and the importance of salt within these hashes.

***
# Working notes

This lab had two parts as part one focused mainly on just showing us how easy it is to get your password from unsalted hashes. As you can see from the picture below, we scramble our password with MD5 and SHA256. The issue with this is that its all predetermined so popping this into a Rainbow table, we can get it easily unscrambled.

![image](https://github.com/user-attachments/assets/c27136d8-3f82-44ca-8592-9bbe4b14add3)


Now on to the main focus on the lab, salt and cracking these passwords. Salted passwords give longer and more complex hashes which becomes harder to crack, not to mention that you can also rerun these hashes in order to scramble them even further. Making it much harder to decipher them. To start off part 2, we needed to go back into [[Lab 5.1 - Password Guessing]] and figure out which of the four accounts had admin access. Once in, we need to pull the etc/passwd file and etc/shadow file over into our main system. 

![image](https://github.com/user-attachments/assets/508d5f13-1d60-4f28-99a4-457a0d4b203a)

Now with these files we can start breaking into their hashed passwords using two tools, [[jtr]] and [[hashcat]].



***
# Trouble shooting