# Network map

![{35388847-7D33-42CE-9CAA-8C8DEBAA6B2C}](https://github.com/user-attachments/assets/73e4762a-bb62-462f-9947-3e5684bc319e)

# Research tasks

## How to create, set up, and use DHCP

- https://documentation.ubuntu.com/server/how-to/networking/install-isc-dhcp-server/index.html


`sudo apt install isc-dhcp-server`

`sudo vi /etc/dhcp/dhcpd.conf`

Remove the two lines of uncommented code after 'option definitions common to all supported networks'

(in the file)

```
subnet 172.16.150.0 netmask 255.255.255.0{

 range 172.16.150.100 172.16.150.150;

 option routers 172.16.150.2;

 option domain-name-servers 172.16.150.2;

}
```

`sudo systemctl restart isc-dhcp-server.service`

`sudo systemctl status isc-dhcp-server.service`

## Nginx webserver

- https://ubuntu.com/tutorials/install-and-configure-nginx#2-installing-nginx 

`sudo apt install nginx`
`cd /var/www/html`
`sudo vi index.nginx-debian.html`

## Deleting an agent off wazuh

- https://documentation.wazuh.com/current/user-manual/agent/agent-management/remove-agents/remove.html

`sudo /var/ossec/bin/manage_agents`

## Setting up a passwordless login from windows10 to Linux

- Should be similiar to setting up a ssh keypair

# Requirements 

- All systems should have an accurate hostname. ✅ 
- All Linux systems should have a named sudo or administrator user. ✅ 
- The two new ubuntu systems do not have a host firewall enabled, this is ok (for now) ✅ 
- wks1, mgmt01 should be able to surf the internet. ✅ 
- wks1, mgmt01 should be able to navigate to nginx01 ✅ 
- mgmt01 should be able to ssh to nginx01 ✅ 
- nginx01 and dhcp01 should have wazuh agents installed and be able to connect to wazuh ✅ 
- nginx01 should have a custom web page (practice this on jump) ✅ 
- traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address. ✅ 
- traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as - linux to include key generation.  You will need to add a new public key to authorized_keys. ✅ 
- dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150. ✅ 
- WKS1 should use dhcp addressing ✅ 

# New boxes

## Traveler
- Replaces rw01, Windows 10 box

![{41BCFABC-1D92-4557-B0AB-503637FBDC62}](https://github.com/user-attachments/assets/ac22ad58-c937-413a-b9a8-b412a2cb3225)


## edge01
- Replaces fw01

![{60F1E1A7-3587-4655-BC29-048ECC00DB69}](https://github.com/user-attachments/assets/ab6f9a68-c026-47d6-956b-53da83c9e1e8)


## nginx01
- Replaces web01, Ubuntu need to learn how to set up nginx

![{60C9C382-F2AA-415C-9194-6F48A1312F07}](https://github.com/user-attachments/assets/39080f74-0f10-4a5f-9b44-5002fa3899b2)


## dhcp01
- New box, used to give an address to wks01

![{87D5E6C8-493A-46A9-896A-4BF780094235}](https://github.com/user-attachments/assets/0082f6bd-c4b6-4857-9fcc-1cedd8ad0892)

