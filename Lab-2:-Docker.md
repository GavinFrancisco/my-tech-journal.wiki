# Lab Description
In this lab, we are given a new Ubuntu box that we will use to install and run docker on. 
***

# Working Notes

## Preset up
As with every new box, we need to set it up so it can function with our other boxes. Because we are using Ubuntu, I need to take new notes and research about setting it up with the standard IPs, default gateway, DNS server, host naming, disabling root, and also adding a new superuser. All this can be found in the [[Ubuntu]] commands section. 

## Installing Docker

Now that our docker box is up and running we need to actually get docker working by installing it first. Running the commands below will allow you to install docker.

`sudo apt install apt-transport-https ca-certificates curl software-properties-common`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

`sudo apt install docker-ce` 

Now that it is installed, we can do a test by running `sudo docker run hello-world`. This will pull a simple docker image called hello-world and print a simple message out to the screen as seen below.

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/4bb27664-9734-471a-86d8-880862191ddc)


## Docker Compose

Now that docker is installed, we can install docker-compose which is mainly used for creating and running multiple containers. 

`sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

`sudo chmod +x /usr/local/bin/docker-compose`

Now check that it is installed by running the command below and seeing the version

`docker-compose --version`

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/9a3f5a8d-47bc-4f87-93aa-6bfcdb13f699)


## Setting up an image to run WordPress

Now we get into the fun stuff in which we will create a docker-compose.yml file in order to set up a WordPress website.

For starters, always make sure to create a new directory for it as it is helpful to keep everything in one area. Use `mkdir wordpress` and `cd wordpress`.

Now install MySQL or MariaDB (I will be using MySQL) for the database of the server. We will run `sudo apt install mysql-server` to get the install working. Once installed, go into MySQL `mysql -u root -p` and then create a database using `CREATE DATABASE (name);`. Now we need to create the user to access the database, do this by `CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';`. Now give the user privileges to that database by running `GRANT ALL PRIVILEGES ON (database name).* TO 'username'@'localhost';`. Now flush those privileges by simply `FLUSH PRIVILEGES;` then exit.

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/be8bfb2a-9574-42d0-82b0-bf4716c29a2c)
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/533f1e69-78c6-455f-b32a-1e29e987e208)


Now we need to create the file in order for our WordPress to run using the command `vi docker-compose.yml`. This will create a blank file that we will fill with the data it needs to run. Now this is the easiest part to mess up so take a look at the problems and solution section below for tips. Below is my file 

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/d2ca9d31-4edf-41cc-9cdb-1f7431bd1a44)


Now go to http://(IP or hostname):80 to access the WordPress. It will ask for some basic setup and then prompt you to log in. Once logged in you should see the home screen. 

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/2304aa3b-d171-438b-9f2d-38fea22e8dc0)

Now that you are in, try creating a test page by hitting the plus and then Page. Have some fun with it and then publish it! This is mine below, plain but simple :)

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/e55def28-b7c7-4af5-ae1b-cec6d5a9dc70)


***

# Tech Terms
_Configure networking and netplan on your Ubuntu system_

- Unlike CentOS, we have to edit a file and mainly set the conditionals instead of using GUI. I have some steps laid out within the [[Static IP configuration]], or at least some basic steps to get your system up and running.

_The differences in adding a sudo user_

- I do have some notes already in the [[Adding a named user]] part of the [[Ubuntu]] section of my commands section. The only real difference is that we add it to the actual sudo section, not the wheel like in CentOS.

_some of the frequently used docker commands_

- `docker ps` = Shows every active image you have running
- `docker-compose up` = Shows every step the system takes to run the box and is very helpful for troubleshooting. 
- `docker-compose down` = to shut down any images running with the command 

***

# Problems and Solutions
- docker-compose.yml is very annoying with its spacing... so don't rely on copy and paste to fix it for you, just do simple spacing and keep it consistent. 
- For example: one space for db and WordPress, then two spaces for everything in them, then lastly 3 spaces for internal data (like for volumes or environment.)
- You are not creating a new user here, you are using the same one as before so include the data you created above when it asks for anything about a user / password or the database name.

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/106d0d54-f2c5-49fa-9e41-b908638eba91)
