# Class description
In this class activity, we focused on cracking hashed passwords and the importance of salt within these hashes.

***
# Working notes

This lab had two parts as part one focused mainly on just showing us how easy it is to get your password from unsalted hashes. As you can see from the picture below, we scramble our password with MD5 and SHA256. The issue with this is that its all predetermined so popping this into a Rainbow table, we can get it easily unscrambled.

![image](https://github.com/user-attachments/assets/c27136d8-3f82-44ca-8592-9bbe4b14add3)


Now on to the main focus on the lab, salt and cracking these passwords. Salted passwords give longer and more complex hashes which becomes harder to crack, not to mention that you can also rerun these hashes in order to scramble them even further. Making it much harder to decipher them. To start off part 2, we needed to go back into [[Lab 5.1 - Password Guessing]] and figure out which of the four accounts had admin access. Once in, we need to pull the etc/passwd file and etc/shadow file over into our main system. 

![image](https://github.com/user-attachments/assets/508d5f13-1d60-4f28-99a4-457a0d4b203a)

Before we start dehashing it, we need to unshadow our file. Simply put we are creating an easier to read password file for our tools to read by putting etc/passwd and etc/shadow together. As seen below, we run `unshadow` and then put our files, then lastly put the output into the file called jtr.txt

![image](https://github.com/user-attachments/assets/53964fef-344d-4366-90ed-c5c316323b35)


Now with these files we can start breaking into their hashed passwords using two tools, [[jtr]] and [[hashcat]]. Click on the blue hyper links in order to get a deeper look into what the commands are doing. As seen below, we can de-hash these passwords in order to get their full login information. The first picture shows Jack The Ripper and the second shows hashcat.

![image](https://github.com/user-attachments/assets/f95e7398-967a-4bd0-a061-2ab925d82148)

![image](https://github.com/user-attachments/assets/19e25926-38fd-4400-b4ed-0d04dd54dae0)
![image](https://github.com/user-attachments/assets/3fd7ac84-7ed4-410e-8964-5e9ae0aa5339)



You can also do some reverse enginering on the passwords too! Once you have is, you can follow the scamble patterns and run it through python in order to really test if you found the correct password or not.

![image](https://github.com/user-attachments/assets/5c813ea3-140b-4e77-83eb-de351b4d92ea)


***
# Trouble shooting
No main problems here, just trying to understand JTR along with making sure I don't test too many passwords at once in order to not crash our VMs