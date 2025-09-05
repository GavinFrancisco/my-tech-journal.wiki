# Class activity description
In the activity, we focused on file inclusion vulnerabilities in which we can run code through one web server into another
***

# Working notes
For starters, we created a web server with php page and a couple html buttons that lead to other sites. Now comes the fun part as we now need to figure out a way to get the passwd file found within our box. Just a simple exploit that allows the page being read to be changed to the /etc/passwd file. We'll also do this again but instead displaying the OS-version as seen in the pictures below.

<img width="608" height="359" alt="{483B3A0D-D8FB-41FE-B7BD-1A6A0475B0BB}" src="https://github.com/user-attachments/assets/939e60eb-e030-4716-a062-32651d151ba7" />

<img width="624" height="169" alt="{FCFEE530-399F-4719-A55B-7AF75DFD8DB8}" src="https://github.com/user-attachments/assets/998b6ccf-d63e-42ac-83dc-909733e15f08" />

Part 2, starts the file inclusion. First we'll run a second server using python code (`python -m http.server 8000`) and copying the php.ini file over, this part is very important as we need to make sure `allow_url_include` is On! We can now create a rfi.html file, rerun our python server adding `-c php.ini` at the end. Now go back to the main server, in the url change the page to the python server like seen below and you should now see the file getting run

<img width="622" height="279" alt="{AEE2FABB-5CAE-4D24-BCBD-BDD17F1CBEF2}" src="https://github.com/user-attachments/assets/6924f7fe-14d2-4819-a3c7-e7ca0a178006" />


Last, we need to execute some code via our web servers. We can do this by creating an executable php file within our directory. I changed the file to rfi.php and told it run a simple `ls -l` command. Then with the web server and the python server running, we can target the newly created file and watch the magic!

<img width="625" height="258" alt="{90F2B649-1FF3-4D48-A03E-1C8D48596922}" src="https://github.com/user-attachments/assets/64129890-c8af-4fef-9525-a4a51b661453" />


***

# Trouble shooting