# Wazuh - description

Wazuh is a free and open source security platform that unifies XDR and SIEM protection for endpoints and cloud workloads. This will be used to replace our log servers showing us reports, incidents, and over important logs

***
# How to use / Commands

## Installing Wazuh

First pull the installer using git, I am using 4.3 but change that to any edition you so please. Then run the installer, you can do this in one line as seen below.

![image](https://github.com/user-attachments/assets/ffa1d46c-27a6-4685-97bc-4b13cc46aa62)

It will take a while to install and get running but in the end you will see a screen similar to below. 

![image](https://github.com/user-attachments/assets/8b5e4719-8354-496d-b15c-e7139478b1c1)

Then go to the website using the IP address on the machine installed. Using the username and password displayed at the end of your install, login and you should be in!

![image](https://github.com/user-attachments/assets/b6d39be3-8012-437e-9dde-09594cc23f64)

## Creating an agent

To create an agent, you'll click on the agent button and then add an agent. This will then walk you through some steps in order to install another agent. For this example, I will show how to install on a Centos 7 machine. 

First cast the command below on the Centos 07, adding it to the centos machine.

![image](https://github.com/user-attachments/assets/aa418878-604c-4399-a015-34e86dc52489)

Then reload the systems using the commands below.

![image](https://github.com/user-attachments/assets/e30f6422-956a-492a-84cd-431f8aee2804)

Then install wazuh and run the agent

![image](https://github.com/user-attachments/assets/cbe669e0-c251-4787-aac7-05eef0a64eda)

Then if the install has worked correctly, refresh the wazuh page and you should see the new agent. 

![image](https://github.com/user-attachments/assets/e40b8ec2-20c3-4d78-b9f3-6f50f08055ce)

## How to change a user password

First download the password changer, do note that you don't need to reinstall it if its already installed.

![image](https://github.com/user-attachments/assets/3066122f-100f-4889-9b8a-15e32a074a5a)

Next run the command below, changing the `-u` to the username and `-p` to the password you want to set on the machine.

![image](https://github.com/user-attachments/assets/dde89add-a358-4496-9ea2-abd919910eca)

Then reload the system and it will be set!

![image](https://github.com/user-attachments/assets/7888a460-d25c-4598-b771-a826cc853137)

## Stuck loading

Sometimes wazuh doesn't always wanna work and when accessing it via the webpage it doesn't always load, try the commands below as usually one of them isn't started.

```
sudo systemctl start wazuh-manager
sudo systemctl start wazuh-dashboard
sudo systemctl start wazuh-indexer
```

***
# Trouble shooting / Tricks