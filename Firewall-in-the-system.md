# Firewall in the system
`firewall-cmd --permanent --add-port=X/protocol` or `--add-service=X`
- Replace the x with either the port or service you wanna add to the firewall

`firewall-cmd --reload`
- Use this command after doing any command to reload and set your new rules for the firewall. 
