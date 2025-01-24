# Lab Description
In this lab, we focused mainly on setting up four of our boxes. These being [[fw01]],[[log01]],[[rw01]], and [[web01]]
***
# Working Notes

## Step 1: Setting up systems

### Setting up rw01

Rw01 is our basic ubuntu box and has some pretty basic set up thanks to [[nmtui]] being a GUI for routing. 

![image](https://github.com/user-attachments/assets/3973ccfa-4ea4-42ce-9b65-32fc12e6a0b0)

![image](https://github.com/user-attachments/assets/9c5d01dd-aca4-4e3c-80e7-c0af35e52e4a)

We can also check our internet connection to ensure that everything is working properly. 

![image](https://github.com/user-attachments/assets/fe172382-2b5f-48ae-811d-34efbf656330)

### Setting up fw01

Fw01 is not as simple as this is command line [[VYOS - Firewall]] meaning I'll have to learn and execute all the command via command line. I won't be going into as much detail here as the [[VYOS - Firewall]] section has more indept commands, below is just going to be short blerbs on what they are and do.

- Setting hostname

![image](https://github.com/user-attachments/assets/1120c35f-e03e-486d-9147-939914e243ce)

- Ensuring proper connections with your eths

![image](https://github.com/user-attachments/assets/8b0eb2dd-159f-442b-95a3-7d8f22f74db2)

- Configuring hops

![image](https://github.com/user-attachments/assets/422ee09c-e0e7-465e-8b9b-7d9937f597f4)

At this point you should be able to access the internet, however for me I could not and needed to add an outbound rule. Once again this will be explained better in the [[VYOS - Firewall]] page but below are simple screenshots.

![image](https://github.com/user-attachments/assets/bd444272-db9a-4e15-a18d-1f046d75e8e4)


### Setting up web01

Web01 is very similar to rw01 as both linux boxes, this one just being centos07. We'll set it up the same using [[nmtui]] but well have to add a few rules in our fw01 to ensure it can ping outwards. Because web01 is inside the network, it needs to get permissions from the firewall to ping outwards. 

![image](https://github.com/user-attachments/assets/c8c1805a-2c9c-49d9-b4fd-d95f63ca3ca5)

This should allow you to ping 8.8.8.8 but not google.com

![image](https://github.com/user-attachments/assets/8fa27660-5f6b-4970-85d7-e9287cbe59ea)

The command below will allow you to ping both

![image](https://github.com/user-attachments/assets/ea533c9d-7063-4100-9a3c-b652882026a0)

### Setting up log01

Once again, we have another Centos07 machine meaning to use [[nmtui]] and since we already have the rules set, it should be able to ping google.com no problem.

![image](https://github.com/user-attachments/assets/8ab8e96b-adbc-44a9-8601-eea7a9aabda7)


## Step 2: Creating a web-server

Now that our four systems are up and running, lets start adding programs to them! Our web01 will need to start a web-server so lets first ensure that its up and running. 

![image](https://github.com/user-attachments/assets/796de813-0868-4135-8179-d693b62087db)

Lets also ensure that we can post it ourwards as right now our personal firewall is blocking it.

![image](https://github.com/user-attachments/assets/ee43dc4c-5f6c-4295-9906-2a7173af6d03)

Like always, make sure you refresh and save :)

![image](https://github.com/user-attachments/assets/2d3dfbc7-3578-49ed-bc38-0463049fbe9b)

Now logging into rw01 well need to do just one more step in order to ensure we can access it. Since rw01 is outside the network, we need to set a hop in order to anything on its IP range. 

![image](https://github.com/user-attachments/assets/8c168f6e-c598-40a3-b8a6-e942817d12c0)

Now we go to the website well see its there!... or at least the test page is!

![image](https://github.com/user-attachments/assets/cc3353b4-683f-4f96-afb7-f5abdfee58f7)

## Step 3: Creating a working log-server

Now that our web01 is posting out its web-server, lets set up a log-server on log01 in order read errors and messages on our other systems. Once again, well have to test rsyslog to see if its installed and running

![image](https://github.com/user-attachments/assets/8e7e82aa-5338-426d-880f-5417f9c1bcb6)

Well now need to go into /etc/rsyslon.conf file and change two setting to ensure that its listening on the proper ports. Simply just remove the # on these four lines

![image](https://github.com/user-attachments/assets/f68c050e-fcad-42ef-8038-53b04da1a863)

You can check to make sure its working successfully by running `netstat -tupan | grep 514` and you should see something similar below. 

![image](https://github.com/user-attachments/assets/51bf99d4-e4fa-43e0-b154-5a69b96f3530)

We now need to test our log server by setting up the same thing on web01, enuring its running and then creating a folder called `/etc/rsyslog.d/sec350.conf` as they will tell it where to send the log messages. 

- user.notice = messages
- @172.16.50.5 = receives messages

![image](https://github.com/user-attachments/assets/a9393a02-fb54-40f0-8481-3e1cbabe089e)

Lets now do a test run to ensure everything is running smoothly. Lets restart both our servers to save our changes. Now run the command below to send a message to log01

![image](https://github.com/user-attachments/assets/6b3ae07d-96bc-4090-b483-e77ac651829e)

Lets now check log01 and you should see our test message!

![image](https://github.com/user-attachments/assets/fb0213c8-8e03-4060-bfa5-6c2cf9e9bcad)


## Step 4: ssh

Our final step of lab 1.1 is to ensure all systems can ssh into one another. This is a simple step as we already set up all the systems so its just a few quick commands and we are done!

![image](https://github.com/user-attachments/assets/649229df-dec4-47ae-a645-793ea185db31)


***
# Trouble shooting and Problem solving

There was some problems around my firewall as mentioned earlier but other than that the lab went smooth. Most of it was trying to remember commands and ensuring everything was set properly. 