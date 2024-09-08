# Lab Description
In this lab, we started learning about scripting basics, using [[nmap]], and using [[/dev/tcp]] file. 
***

# Working notes

We started this lab by executing a simple command of `bash -c "echo >/dev/tcp/10.0.5.21/80"` to help us understand and create our own script on using [[/dev/tcp]]. Below is the files used, the out put and lastly the script.

Deliverable 2

![image](https://github.com/user-attachments/assets/a5836f07-e0a7-49f4-b650-c7b40d1fcd9b)

![image](https://github.com/user-attachments/assets/538f5e31-af61-454a-9c31-7f709977105f)

![image](https://github.com/user-attachments/assets/f3d0cc8c-dae7-43a9-865d-2e2af2bd53a2)

![image](https://github.com/user-attachments/assets/0262a58f-c207-4edc-bd51-9fb9ada0c423)

```
#!/bin/bash

hostfile=$1
portfile=$2
echo "Welcome to port testing!"
for host in $(cat $hostfile); do
  for port in $(cat $portfile); do
   if 2>/dev/null >/dev/tcp/"$host"/"$port"
   then
     echo "success at "$host":"$port""
   else
     echo "failure at "$host":"$port""
   fi
  done
done
```


***

# Trouble shooting and problems
No real problems, still learning/remembering how to create bash scripts!