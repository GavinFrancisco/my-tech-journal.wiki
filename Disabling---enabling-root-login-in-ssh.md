# Disabling / enabling root login in ssh
`sudo vi /etc/ssh/ssh_config` (This file will allow us to change the settings of ssh)

![image](https://github.com/GavinFrancisco/my-tech-journal/assets/113852568/9ebf1b1f-25c4-4e4e-be22-46246799de00)

* As seen above, simply just change the `PermitRootLogin` to either yes or no, then save it

`systemctl restart sshd` (to save the changes)