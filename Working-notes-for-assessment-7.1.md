# Network map

![{35388847-7D33-42CE-9CAA-8C8DEBAA6B2C}](https://github.com/user-attachments/assets/73e4762a-bb62-462f-9947-3e5684bc319e)

# New boxes

## Traveler
- Replaces rw01, Windows 10 box

## edge01
- Replaces fw01

## nginx01
- Replaces web01, Ubuntu need to learn how to set up nginx

## dhcp01
- New box, used to give an address to wks01

# Research tasks

## How to create, set up, and use DHCP

## Nginx webserver

## Deleting an agent off wazuh

## Setting up a passwordless login from windows10 to Linux

# Deliverables 

## Deliverable 1: 
- Backup your current fw01 configuration github, provide a screenshot of the raw commands necessary to reconstitute your firewall.  Remember, there may be some adjustments in IP addresses and rules for your internal systems.

## Deliverable 2: 
- Provide a screenshot of your new web server on jump or practice, you can navigate to it from mgmt01

## Deliverable 3: 
- Practice this on either mgmt02 or wks01.  Figure out how to create a keypair using either powershell or PuTTY, transfer the public portion to one of your linux systems and demonstrate a passwordless login from windows to a linux system.

## Deliverable 4:
- If using jump, take a snapshot of jump before you do this so you can revert it back to the correct network and configuration.