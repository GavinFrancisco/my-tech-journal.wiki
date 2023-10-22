# How to install Apache on your Linux device

***

## What is Apache?
Apache is a free service that allows users to run their web server and tinker via their own download or other third-party downloads. Go to this [link] if you want more information. (https://httpd.apache.org/)
***

## Steps

Step 1: You can either use shh/putty or the Linux terminal and make sure you can sign into an account that can gain admin privileges

Step 2: First gain sudo privileges and add http + https ports to your firewall using the command `firewall-cmd --zone=public --add-service=http --permanent` and `firewall-cmd --zone=public --add-service=https --permanent`. Then check the command worked by first doing `firewall-cmd --reload` to refresh and reboot the firewall then `firewall-cmd --list-all`

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/6dc8fe1a-ae4b-44d2-a617-791ac34ab4eb)


Step 3: 