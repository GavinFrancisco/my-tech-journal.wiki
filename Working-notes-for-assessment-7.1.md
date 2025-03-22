# Network map

![{35388847-7D33-42CE-9CAA-8C8DEBAA6B2C}](https://github.com/user-attachments/assets/73e4762a-bb62-462f-9947-3e5684bc319e)

# New boxes

## Traveler
- Replaces rw01, Windows 10 box

![{41BCFABC-1D92-4557-B0AB-503637FBDC62}](https://github.com/user-attachments/assets/ac22ad58-c937-413a-b9a8-b412a2cb3225)


## edge01
- Replaces fw01

## nginx01
- Replaces web01, Ubuntu need to learn how to set up nginx

![{60C9C382-F2AA-415C-9194-6F48A1312F07}](https://github.com/user-attachments/assets/39080f74-0f10-4a5f-9b44-5002fa3899b2)


## dhcp01
- New box, used to give an address to wks01

![{87D5E6C8-493A-46A9-896A-4BF780094235}](https://github.com/user-attachments/assets/0082f6bd-c4b6-4857-9fcc-1cedd8ad0892)


# Research tasks

## How to create, set up, and use DHCP

- https://documentation.ubuntu.com/server/how-to/networking/install-isc-dhcp-server/index.html

## Nginx webserver

- https://ubuntu.com/tutorials/install-and-configure-nginx#2-installing-nginx 

## Deleting an agent off wazuh

- https://documentation.wazuh.com/current/user-manual/agent/agent-management/remove-agents/remove.html

## Setting up a passwordless login from windows10 to Linux

- Should be similiar to setting up a ssh keypair

# Requirements 

- All systems should have an accurate hostname.



- All Linux systems should have a named sudo or administrator user.
- The two new ubuntu systems do not have a host firewall enabled, this is ok (for now)
- wks1, mgmt01 should be able to surf the internet.

![{BF8EE56C-B775-4C1A-A409-699BCD63F627}](https://github.com/user-attachments/assets/2c6ad613-8873-498c-8a5c-4702d7352073)
![{1B185F41-DF26-4A72-9E93-9A170BC49B15}](https://github.com/user-attachments/assets/b5e3ca80-5f10-4bd5-b123-f55b32a50eaf)

- wks1, mgmt01 should be able to navigate to nginx01
- mgmt01 should be able to ssh to nginx01
- nginx01 and dhcp01 should have wazuh agents installed and be able to connect to wazuh
- nginx01 should have a custom web page (practice this on jump)
- traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address.
- traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as - linux to include key generation.  You will need to add a new public key to authorized_keys.
- dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150.
- WKS1 should use dhcp addressing


# Deliverables 

## Deliverable 1: 
- Backup your current fw01 configuration github, provide a screenshot of the raw commands necessary to reconstitute your firewall.  Remember, there may be some adjustments in IP addresses and rules for your internal systems.

## Deliverable 2: 
- Provide a screenshot of your new web server on jump or practice, you can navigate to it from mgmt01

## Deliverable 3: 
- Practice this on either mgmt02 or wks01.  Figure out how to create a keypair using either powershell or PuTTY, transfer the public portion to one of your linux systems and demonstrate a passwordless login from windows to a linux system.

## Deliverable 4:
- If using jump, take a snapshot of jump before you do this so you can revert it back to the correct network and configuration.