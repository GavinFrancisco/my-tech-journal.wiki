# PHASE 1 - creating the accounts

## Part 1: Firewall
* Step 1: Make sure your firewall has both network adapters and is connected to both network connections. WAN and LAN
* Step 2: Next sign on using the default password and start configuring the WAN and LAN. Type option one and set WAN = em0 and LAN = em1. Now start to set them both up by selecting 2
* Step 3: WAN set up 
> No DHCP, HTTP for GUI, IPv6

> Set up your IP, upstream gateway, and subnet
* Step 4: Lan set up
> No DHCP, IPv6, HTTP, LAN DHCP server

> Set up your IP, upstream gateway, and subnet
* Step 5: This is a good stopping point since you should wait to create the network after everything is installed. 

## Part 2: WKS01
* Step 1: Set your network adapter to the LAN and sign on using the default username and password
* Step 2: Change the name of the workstation by:
> Right-clicking on "This PC" in the folder and his properties, then change settings to rename this computer.
* Step 3: Now let us add an administrative account along with our non-adm account. 
> Open the app "lusrmgr.msc" add a new account and name it "gavin.francisco-loc". Then click on the name and add it to the administrator's group using WKS01-GAVIN\Administrators, then hit ok and log into that account. 
* Step 4: You want to set up an IP address for the workstation for the time being and change it later when you set up DHCP. 

## Part 3: ADD "setup"
* Step 1: As usual, make sure you are connected to LAN.
* Step 2: Make sure you create an admin password after signing on and for the product key hit "Do this later"
* Step 3: Configure the ADD server to the correct network connections. Hit yes to discover other devices and rename the system while also making sure the time is correct. 

## Part 4: Linux / DHCP
* Step 1: Make sure it it connected to the LAN
* Step 2: Sign in and create a new account since root user and its password is annoying to type a million times.
> `useradd` for new user. `passwd (user)` to set that password
* Step 3: Type in `nmtui` and set all the proper network configurations

***

# PHASE 2 - creating the network
## Part 1: Firewall setup
* Step 1: Log in to your local adm account in WKS01 go into the browser and type the default gateway. It should be the same default login. 
* Step 2: Skip over the wizard and leave most of the boxes checked.
> Hostname: fw1-gavin
> Domain: gavin.local
> Primary DNS: 8.8.8.8
> Configure WAN Interface: Uncheck "block private networks from entering via WAN"
> Set a new root password, or don't
* Step 3: Now try pinging google.com on your WSK01. If that fails try pinging your workstation on the firewall and troubleshoot from there. 
* Step 4: Once it is set up, login into other VMS and make sure they can all ping each other. 

## Part 2: ADD
* Step 1: Go to DNS manager and create a new host for each of the VMS you have.
* Step 2: Create a new zone in the reverse lookup zone and set the network ID. Then check and uncheck all the "Update PTR Records" in the new hosts you created. 
* Step 3: Create a new user and give it administrative privileges
* Step 4: Sign into it on WKS01 and change the preferred DNS server to the IP of the server
* Step 5: You should be able to ping the firewall and the domain
* Step 6: Go into control panel, system and security, and then system. Click on change and then set the domain to gavin. If done right you should see your workstation in the Computers folder. 

## Part 3: DHCP finalizing 
* Step 1: Sign into your account and type the command `sudo yum install dhcp`
* Step 2: Now become root and type the command `vi /etc/dhcp/dhcpd.conf`
* Step 3: Copy the code below
> subnet (network ID) netmask (subnet of the ID) {
      
> (tab) option routers (firewall IP);
      
> (tab) option subnet-mask (likely 255.255.255.0);
      
> (tab) option domain-name (gavin.local);
      
> (tab) option domain-name-server (IP of the domain);
      
> (tab) range (start ip) (end ip);
> }

* Step 4: If all has worked correctly you should now be able to type `systemctl start dhcpd` and check on its status using `systemctl status dhcpd`. Lastly, type `systemctl enable dhcpd` 
* Step 5: Now allow other accounts to use the DHCP by `firewall-cmd --add-srevice=dhcp --permanent`, then `firewall-cmd --reload`, now if you type `firewall-cmd --list-all`. You should see under services that dhcp is there. 
* Step 6: Go back into your WKS01 and convert the IP address to automatic
* Step 7: If you use the command `ipconfig /all` you should be able to see the DHCP server and a new IP address. 

