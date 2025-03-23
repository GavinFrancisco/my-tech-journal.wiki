# Fw01 - midterm reset

## configure commands edge01
```
Network adapter 1: WAN
Network adapter 2: DMZ
Network adapter 3: LAN
set system host-name edge01-gavin
set system name-server 10.0.17.2
set interfaces ethernet eth0 address 10.0.17.116/24
set interfaces ethernet eth0 description Gavin-WAN
set interfaces ethernet eht1 address 172.16.50.2/29
set interfaces ethernet eth1 description Gavin-DMZ
set interfaces ethernet eth2 address 172.16.150.2/24
set interfaces ethernet eth2 description Gavin-LAN
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
```

## Internet access to zones
### DMZ
```
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit/save
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
```
### LAN
```
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
commit/save
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
```
### MGMT
```
set nat source rule 30 outbound-interface eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
```

## firewall segmentation
```
set zone-policy zone WAN interface 'eth0'
set zone-policy zone DMZ interface 'eth1'
set zone-policy zone LAN interface 'eth2'
set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
```

## Rule 1

### DMZ-to-LAN
```
set firewall name DMZ-to-LAN default-action 'drop'
set firewall name DMZ-to-LAN enable-default-log
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'
```
### DMZ-to-WAN
```
set firewall name DMZ-to-WAN default-action 'drop'
set firewall name DMZ-to-WAN enable-default-log
set firewall name DMZ-to-WAN rule 1 action 'accept'
set firewall name DMZ-to-WAN rule 1 state established 'enable'
```
### LAN-to-DMZ
```
set firewall name LAN-to-DMZ default-action 'drop'
set firewall name LAN-to-DMZ enable-default-log
set firewall name LAN-to-DMZ rule 1 action 'accept'
set firewall name LAN-to-DMZ rule 1 state established 'enable'
```
### LAN-to-WAN
```
set firewall name LAN-to-WAN default-action 'drop'
set firewall name LAN-to-WAN enable-default-log
set firewall name LAN-to-WAN rule 1 action 'accept'
set firewall name LAN-to-WAN rule 1 state established 'enable'
```
### WAN-to-LAN
```
set firewall name WAN-to-LAN default-action 'drop'
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 1 action 'accept'
set firewall name WAN-to-LAN rule 1 state established 'enable'
```
### WAN-to-DMZ
```
set firewall name WAN-to-DMZ default-action 'drop'
set firewall name WAN-to-DMZ enable-default-log
set firewall name WAN-to-DMZ rule 1 action 'accept'
set firewall name WAN-to-DMZ rule 1 state established 'enable'
```

## Port forwarding traveler to nginx
```
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-rule eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
```

## Port forwarding traveler to jump ssh

```
set nat destination rule 10 destination port 22
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.4
set nat destination rule 10 translation port 22

set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 10 destination port 22
set firewall name WAN-to-DMZ rule 10 protocol tcp
```
Create the keypair in powershell, then ssh into the user 
```
ssh-keygen
cat /.ssh/id_rsa.pub
ssh 10.0.17.116
```

Now create the directory and authorized_keys

```
sudo mkdir .ssh
cd .ssh
sudo mkdir authorized_keys
sudo chmod 700 /home/gavin/.ssh
sudo chmod 600 /home/gavin/.ssh/authorized_keys
nano key
```
paste the public key in the file key, save, and then try ssh again


***
# FW01

![image](https://github.com/user-attachments/assets/f52349e7-c0a4-43a3-abd4-bf59a45082a2)

![image](https://github.com/user-attachments/assets/3363c8c5-8084-4936-ab49-1bb097e31bd0)

![image](https://github.com/user-attachments/assets/c68a4c4e-4898-4db3-87bd-95ac6a0584e1)

![image](https://github.com/user-attachments/assets/16e61011-0ecc-43a5-ab44-8da9202f78d1)


# Fw-MGMT-01

![image](https://github.com/user-attachments/assets/bb265296-4f7f-4c7e-9968-ef08c45e17a1)

![image](https://github.com/user-attachments/assets/3e8c8aa1-cd18-4fa9-b939-455246b68a75)
