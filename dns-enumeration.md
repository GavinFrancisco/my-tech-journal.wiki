# DNS Enumeration - description
DNS enumeration is when you pull all data in the DNS server from a domain. This is helpful for discovering vulnerability as it shows digital footprints. 
***
# How to use 

In [[Activity 3.1 - DNS Enumeration]] I mentioned it breifly but we used the `dig` command which helps reveal all information in a DNS nameservers. We started this by first targeting 8.8.8.8 with `dig @8.8.8.8`. Next we use `+short` which is used in verbose form or provides addition details. Lastly we used `NS zonetransfer.me` which is saying to pull information from the NameServer zonetransfer.me

![image](https://github.com/user-attachments/assets/fb4bc24f-ac70-44b0-936d-411b8848e65e)

As you can see above, we got two files called `nsztm2\1.digi.ninja.`. We are then gonna use `dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt` which is going to create a zone transfer of the nsztm1 file and move that to the zt.txt file. Now do the same thing but use nsztm2 file but use >> to add data to the zt.txt file instead.

![image](https://github.com/user-attachments/assets/60429976-4183-4a42-b8c5-37281092309f)

Now lastly we can use Grep and awk to sort this data so we can focus on hostnames and IPs only as without it, it becomes hard to read and understand. The `grep -Eo` command is used to exclude everything else that does include both a-z/A-Z along with numbers followed by periods. This ensures that we are only left with letters along with numbers following periods most likely being IPs. The awk command `awk {'print $1","$5'}` us used for only printing certain fields, in our example is helps print only the hostnames and IPs

![image](https://github.com/user-attachments/assets/b2d52eca-dc6c-4a97-8a61-acd6bebd66a7)


***
# Trouble shooting / tricks