# Lab Description

In this lab, we focused on setting a standard time on our systems in order to verify the integrity of our logs

***
# Working Notes

An issue with having multiple different systems is that everyone can be off by a few seconds or minutes. This can lead to verification issues across systems and logs so in this lab we are going to create a time standard in order to ensure all of our systems are on the same time. This lab also has a lot of repeating steps as we're basically running the same few commands across three different systems. 

Starting on [[rw01]], we can run a simple `date` command showing us the date and time, however, we are going for my precise accuracy so lets do some commands and change that.  

![image](https://github.com/user-attachments/assets/d51b3f87-1bcd-4687-8536-0fbba61637a1)

Going into '/etc/rsyslog.conf' we can change a few lines of code in order to get a more precise time. Adding the code below and commenting out the Actionfile will get us the results we are looking for.  

```
$template precise, "%timestamp:::date-rfc3339% %hostname%
%syslogtag%%msg:::drop-last-lf%\n"

*.* ?precise
```

![image](https://github.com/user-attachments/assets/962230e3-722b-461d-8cf7-59560aa6e8ea)

Now with that in place, lets run another `logger` test command and see the difference!

![image](https://github.com/user-attachments/assets/e04f6752-d0ea-4683-96ef-9b75801d49d6)


***
# Trouble Shooting and Problem Solving 