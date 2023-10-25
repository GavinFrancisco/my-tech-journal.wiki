# How to set up a DHCP server on FS02 - IN POWERSHELL!!!
1. Step one is to get into powershell by simply typing `powershell` into the command line

2. Now we need to install DHCP using `Install-WindowsFeature DHCP -IncludeManagementTools`

3. If that installed correctly you should get a little screen kinda like this. Focus on the success = True part
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/060cf116-d06e-42fd-b4de-3ff13a035b93)

4. Now add you server by using `Add-DhcpServerInDC -DnsName "" -IPAddress ""`. Fill in the blank "" with your information. Check to see it was created by running `Get-DhcpServerInDC`
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/3df1c83e-4ca5-4c6a-bb14-eebe10a13820)


5. Now add your scope range of IPs you want to use by typing `Add-DhcpServerv4Scoper -Name "fs02-gavin.gavin.local" -StartRange "10.0.5.150" -EndRange"10.0.5.200 -SubnetMask 255.255.255.0"`
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/6ae300dd-49b1-4a53-ba31-dabb4bde6fa7)


6. Now we need to add the router and DNS IP to the DHCP to send out to its clients. First the router - `set-DhcpServerv4OptionValue -scopeid 10.0.5.0 -Router 10.0.5.2`. Now the dns Server - `set-DhcpServerV4OptionValue -scopeid 10.0.5.0 -dnsServer 10.0.5.10`
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/ce6fec16-fd3a-49c8-9b10-daca72020100)


6. For our lab, I ended up reserving an IP for our workstation by using the reserver command - `Add-DhcpServerv4Reservation -ScopeID 10.0.5.0 -IPAddress 10.0.5.150 -ClientID "MAC ADDRESS OF DEVICE"`
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/4f63227b-5699-4d76-93f7-997508fe8fdc)


7. Now if everything is correct you can go to the device you saved that IP for and you should have everything all set!
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/08575b84-8bb2-4a48-9690-42bb626d804e)
