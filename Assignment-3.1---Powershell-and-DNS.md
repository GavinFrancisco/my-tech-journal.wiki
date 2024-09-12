# Assignment Description
In this lab, we created a basic powershell script to grab hostnames and display them along with their IPs
***
# Notes

Below is the code used in this lab. For starters we used two parameters defined at the start, this allows us to put words after the script call to be inputted as those variables. Next we move into a simple for loop which we use to go through the an entire IP range. Next we run a Resolve-DnsName check an if statment, basically saying if there data here, then we can keep the loop going, if not then move onto the next one. Lastly we pull that data into a statement called namehost and only pull out the NameHost using the `select NameHost command`. Then display the IP address along with host name.

```
param(
   [string]$IpNetwork,
   [string]$resolveIp
)

for ($i = 1; $i -le 255; $i++){
   if(Resolve-DnsName -DnsOnly "$IpNetwork.$i" -Server "$resolveIp" -ErrorAction Ignore)
   {
      $nameHost = Resolve-DnsName -DnsOnly "$IpNetwork.$i" -Server "$resolveIp" -ErrorAction Ignore | select NameHost
      Write-Host "$IpNetwork.$i $nameHost"
   }
}
```
