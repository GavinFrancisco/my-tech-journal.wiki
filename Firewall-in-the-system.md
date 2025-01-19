# Firewall in the system
`firewall-cmd --permanent --add-port=X/protocol` or `--add-service=X`
- Replace the x with either the port or service you wanna add to the firewall

![{25AC82B6-5BFD-4C24-AD1E-DA697DB9364D}](https://github.com/user-attachments/assets/c464c6f9-263b-4a38-b1e3-06689549ec79)


`firewall-cmd --reload`
- Use this command after doing any command to reload and set your new rules for the firewall. 
