# Class Description
In this class activity, we focused mainly on using [[nmap]] to do a technique called [[dns enumeration]]
***
# Working notes

Throughout this lab we focused mainly using nmap but also about uploading our code to our tech journals for future use. As seen below I have two code blocks in which I will talk about in detail about their during this lab.

For starters we had to create a script that would take an two inputs (an ip range and port) and then run a scan on them to test if it was DNS server. We checked this by looking at port 53, the default port for DNS. Below is the script

```
#!/bin/bash

ipnetwork=$1
port=$2
echo "ip,port"
for ((i=1;i<255;i++));
do
   if 2>/dev/null >/dev/tcp/"$ipnetwork"".""$i"/"$port"
   then
     echo "$ipnetwork"".""$i":"port"
   fi
done
```
Next we had to run a similar script that we created in order to run an nslookup against a range of IPs in a network. We took in two inputs, one being the IP network and the other being our dns server. Below is the script

```
#!/bin/bash

ipnetwork=$1
dns=$2

echo "Ip resolution for ""$ipnetwork"

for ((i=1;i<255;i++));
do
   nslookup $ipnetwork"."$i $dns | grep -i "name"
done
```

For the rest of the lab we focused mainly on using nmap, grep, and dig. We started using nmap and grep in order to pull information across a network to figure out only the DNS server, then we would grep the text file so we could focus on that ip. 

![image](https://github.com/user-attachments/assets/c8b4b7ec-adb3-4375-aca6-f2c210b82262)

Next we focused on targeting IP addresses we were given and using grep to only display hostname along with It

![image](https://github.com/user-attachments/assets/0b03ab18-60ab-4ef0-852d-ab4fd4aed7ad)

Lastly we used dig, a command used to pull information from name servers targeting 8.8.8.8 or Google. We then stored this in a file and then used grep in order to desperate it, following a similar output to the previous command in which we only want hostnames and IPs. (Do not this is not the full file as I could not get all of it in one picture).

![image](https://github.com/user-attachments/assets/8126e22e-470b-4655-960f-572952b10785)


***
# Trouble shooting
No main problems other than learning scripting