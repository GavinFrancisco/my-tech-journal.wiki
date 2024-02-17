# Lab Description
In this lab, we are givin a new Ubuntu box that we will use to install and run docker on. 
***

# Working Notes

## Preset up
As with every new box, we need to set it up so it can function with our other boxes. Because we are using Ubuntu, I need to take new notes and research about setting it up with the standard IPs, default gateway, DNS server, host naming, disabling root, and also adding a new super user. All this can be found in the [[Ubuntu]] commands section. 

## Installing Docker

`sudo apt install apt-transport-https ca-certificates curl software-properties-common`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

`sudo apt install docker-ce` 


## Docker Compose

`sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

`sudo chmod +x /usr/local/bin/docker-compose`

`docker-compose --version`



***

# Tech Terms
- configure networking and netplan on your Ubuntu system.
- The differences in adding a sudo user as well as 
- some of the frequently used docker commands you have been exposed to. 

***

# Problems and Solutions
-  Remembering to include sudo since I am in a basic user. 
-  docker-compose.yml is very annoying with its spacing...