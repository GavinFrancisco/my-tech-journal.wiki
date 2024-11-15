# Description
This has two parts mainly focusing on using the command find. Suid focuses on user identification and group management while World writable focuses mainly on giving access to all users. The commands below are used to filter these out in order to find the files easier.

***

# How to use / Commands

## Suid

![image](https://github.com/user-attachments/assets/9a292d00-5414-43ce-973b-afdd0d2c56c6)

### find
- Calls the command

### /
- this is the directory you wanna search, if you don't know just put /

### -perm -u=s
- This searches for users with certain perms, mainly just root

### -type f
- This searches for a file

### 2>/dev/null
- this is for removing error messages on your screen

## World accessible searching

![image](https://github.com/user-attachments/assets/6f764ffa-d534-4ce6-89d0-9170ba223b3b)

### -perm /o+w
- This is looking for files that anyone can access

***
# Trouble shooting
Do not that you may need to use grep as seen in the command for world searching as you can hit alot of false positives