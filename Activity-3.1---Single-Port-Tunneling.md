# Class activity description

In this class activity, we learned about port tunneling and how we can use it for our targets. 

***

# Working notes

In some cases, for some reason, you cannot communicate directly with a service that is running on a target. This can occur when the service is bound to an interface you cannot communicate with (like 127.0.0.1). The service is inaccessible due to firewalls (firewalld) or other filtering devices (a vyos or pfsense firewall).  It is possible that you have access to another target that can access the intended victim. You just don't happen to have access to msfconsole or some of the kali built in tunneling and proxy tools.

We'll be using two kali systems as our rockie box is MIA. We'll first start up a simple website on our target, some basic html nothing special. Now usually once the website is up and running, you'll try to curl it and it will fail. That won't happen while using kali due to its permissions being lighter. However, well still run a tunnel through out local address/port (0.0.0.0:9111) through our targets IP (10.0.17.78:4001) while sshing into the box, now when we try the curl again it will show us the website! Sorry was hungry when doing this lab...

<img width="487" height="242" alt="image" src="https://github.com/user-attachments/assets/76f08de8-0e3d-401f-92c8-cd8701931c98" />

Next up well start a backdoor and get into the box. This next part maybe a bit confusing since they are both kali boxes and using users named gavin... Sorry!

<img width="486" height="207" alt="image" src="https://github.com/user-attachments/assets/ebfaf9da-624a-4fa9-bbaa-95b4cb3b8574" />

Now inside the box, we can start a reverse tunnel so we can access 127.0.0.1 if the website is hosted locally. Now inside the box, you'll create a new user and a keypair on the target's system. Once created, grab the public (copy of it!) key and create a user on our main system adding that keypair to their chain. So when we try our reverse tunnel, it will see that we are trying to access our local hosted website via our second port (4001) while being access via our first port (7000). All while we get in via that burner user we created earlier. This will create us a shell that once we try to curl it via the 127.0.0.1 address and our port (7000) it will display our info.

<img width="623" height="172" alt="image" src="https://github.com/user-attachments/assets/319346ed-bbfc-4189-90ca-9d021e2c896e" />




***

# Trouble shooting
I couldn't manage to get the final deliverable done but I believe that was due to us using a kali-to-kali system rather than kali-to-rockie system