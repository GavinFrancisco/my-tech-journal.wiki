# VYOS - description

VYOS is our command line firewall well be using for the SEC-350 class. 

***
# How to use / Commands

Ensure will all commands you start by using `configure` and then end it with `commit` `save` `exit`

## Hostname setting

`set system host-name (Name here)`

- Sets hostname

![image](https://github.com/user-attachments/assets/e78299f1-50e6-48c5-b4df-fb8118be94b3)


## How to change password on user

`set system login user [username] authentication plaintext-password [new password]`

## Configuring interfaces

`set interfaces ethernet (connection port) description (description)`
- Sets the description of an ethernet conneciton

![image](https://github.com/user-attachments/assets/74dbcef0-04aa-4b7e-a349-a96d8ca65648)

`set interfaces ethernet (connection port) address (IP address/netmask)`
- Sets the IP address and netmask of the port

![image](https://github.com/user-attachments/assets/b6338e57-2dad-46c7-af3e-bfa8906168cd)

`show interfaces`
- shows interfaces

![image](https://github.com/user-attachments/assets/9b3f9b60-dce2-48f5-a430-4be3ef8c640a)

## DNS server

`set protocols static rout 0.0.0.0/0 next-hop (IP address)`
- This will set your next hop to ensure you can ping outside the network

`set system name-server (IP address)`
- This will set whatever IP address you put to be the dns server. Usually just put the IP address of the box

![image](https://github.com/user-attachments/assets/41769fa9-46de-4dee-a68a-4005ff975a49)


## NAT and DNS

`set nat source rule (number) description (description)`
- Rule number can be anything, we used 10 for our example. 

`set nat source rule (number) outbound-interface (ethernet connection)`
- Make this your outbound connection, like WAN

`set nat source rule (number) source address (IP address)`
- Set the IP address as the Network IP. We use 172.16.50.0/29

`set nat source rule (number) translation address masquerade`
- Helps translate DNS to IP so the computer can read it

![image](https://github.com/user-attachments/assets/547a3a4a-a959-40bc-84eb-b534490c2b58)


## Forwarding DNS

`set service dns forwarding listen-address (IP address)`
- IP address should be one of your internal connecitons like DMZ

`set service dns forwarding allow-from (IP address)`
- IP address should be the Network IP, like 172.16.50.0/29

`set service dns forwarding system`
- Sets the command

![image](https://github.com/user-attachments/assets/1d25b002-01eb-4a3a-8c15-48c1e43eb9ff)

## deleting commmands

`delete` then the name of the command

ex: delete firewall name DMZ-to-LAN rule 10

***
# Trouble shooting / Tricks

For some reason, I needed to configure an outbound rule in order for my firewall to ping outwards. Below is the commands and ensure that set this for our outbound connection. For example, my WAN is on eth0 so that's why the rule is set to it. Here is also an article explaining it a bit better, [Link here](https://forum.vyos.io/t/cannot-route-traffic-to-internet/421/6 )

![image](https://github.com/user-attachments/assets/13b37230-7deb-483f-a730-fc7c5bf89dfe)

