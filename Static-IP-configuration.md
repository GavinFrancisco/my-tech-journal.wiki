# Configuring a static IP
`ip link` or `ip add` (for more checking your ethernet name)
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/b006891e-c665-4e28-87a0-fe6fb86c9e8a)

`ls /etc/netplan` (You should see an installer file like the one below)
![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/7ebcc4d0-7d6f-450f-8595-1e6d478886a7)

`sudo -i` (to gain admin privileges for saving the file we will edit)

`vi /etc/netplan/00-installer-config.yaml` (This is not what it will default look like but is very similar in the sense of setting up your network, more just in a text editor)

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/68ad32dd-73c5-4528-a815-cb734d706b98)

## addresses:
-  This is the IP address you'd like to set statically for the box.

## routes:
- This is for your default gateway, hence the default name. Simply just replace the `via:` with the IP address of the default gateway.

## nameservers:
- This is simply just your DNS server, use the `search:` function for the name of the forest and the `addresses:` for its actual IP.

`sudo netplan apply` (This will apply the network settings which you can check with the first command)

***