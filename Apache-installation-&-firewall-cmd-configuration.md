# How to install Apache on your Linux device

***

## What is Apache?
Apache is a free service that allows users to run their web server and tinker via their own download or other third-party downloads. Go to this link if you want more information. (https://httpd.apache.org/)
***

## Steps

Step 1: You can either use shh/putty or the Linux terminal and make sure you can sign into an account that can gain admin privileges

Step 2: First gain sudo privileges and add http + https ports to your firewall using the command `firewall-cmd --zone=public --add-service=http --permanent` and `firewall-cmd --zone=public --add-service=https --permanent`. Then check the command worked by first doing `firewall-cmd --reload` to refresh and reboot the firewall then `firewall-cmd --list-all`

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/6dc8fe1a-ae4b-44d2-a617-791ac34ab4eb)


Step 3: Now once that is added type the command `yum install httpd`, this will install the apache client on your box. Now once that finishes type `systemctl enable httpd`, this will allow your httpd service to run. Replace the enable with start then status, this will then start the server and display the status. 

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/e7436d02-1c21-49ca-b01b-4e2adf24af86)


Step 4: Now type the name of the system into a search bar and you should get a screen that says "Testing 123..." Now to change this you need to add and edit a file to the directory "/var/www/html/". I used a file called index.html and used the command `echo Welcome to Gavin's Best Web Server >> index.html`. then run the command `cat /var/www/html/index.html`, it should print the command from before. If all worked well then you should be able to refresh your page in the browser and see that it updated. 
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/3373a9c4-a461-4dfa-b971-f8922bddf453)
