# IPs

## WAN - 10.0.17.106 / 24

## LAN - 10.0.5.2 /24

# How to configure WAN

1. In the firewall, type 2 and hit enter.
2. Select 1 for WAN
3. Hit no for DHCP
4. Enter the WAN IP (Hint look above)
5. Subnet mask should be set to 24
6. For the upstream gateway enter 10.0.17.2
7. Hit no for DHCP6 
8. Don't put anything in for the IPv6, just hit enter
9. Hit no for HTTP conversion

# How to configure LAN
1. Enter your LAN IP (Hint look above)
2. Subnet mask should be set to 24
3. No upstream gateway, hit enter
4. Same for IPv6
5. No for DHCP server
6. Hit no for the HTTP conversion