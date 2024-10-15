# hashcat - description
hashcat is a dehashing tool
***
# How to use / commands
![image](https://github.com/user-attachments/assets/aa031b18-7aea-4200-be38-98a8502a4c80)

### hashcat
- calls the tool

### -m
- -m 1800 is the decoding method used as if you run `hashcat -h | grep "1800"` we can see that 1800 is sha512, meaning we are decoding it using sha256.

![image](https://github.com/user-attachments/assets/e4850d35-c079-42b3-bbb9-722279f89a39)

### -a
- This is our attack mode in which we are attacking it using MD5

### -o
- This is the output file in which the output gets put into a file called cracked.txt

### file one (etc_shadow.txt)
- This is the basic shadow file, NOT UNSHADOWED UNLIKE [[jtr]]

### file two (tester.txt)
- This is our password file, think of it like the --rules in [[jtr]]

***
# Trouble shooting / tricks

Use website is the hashcat hash examples and is very helpful when trying to figure hash codes and what they may look like. https://hashcat.net/wiki/doku.php?id=example_hashes

Make sure that the ending of your hashed do not have a space as this will throw you an error 