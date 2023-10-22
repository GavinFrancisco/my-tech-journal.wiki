# How to join a Linux server to a domain.

Step 1: You need to install a service to join the domain first. type the command `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`, this will install the realm. 

Step 2: Now allow your domain to join the realm by typing the command `realm join --user=(your-domain-admin-username@yourdomain.local) (yourdomain.local)`. Replace the words in the () with your domain admin and domain.

Step 3: You can check to see if your domain is there by running the `realm list` command and under domain name, you should see your domain. Check your active directory too and a new computer should be joined to the domain once you since into
a user account on the Linux service. 

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/d3f30374-ad06-4643-83fd-047760baaca3)


![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/f4da4fb6-8a4c-42a8-934f-8f9f1827360b)
