# Class Description


***
# Working notes

![image](https://github.com/user-attachments/assets/264bf787-cdec-43b4-9be2-2e3b57c9254c)

```
#!/bin/bash

ipnetwork=$1
port=$2
echo "ip,port"
for ((i=1;i<255;i++));
do
   if 2>/dev/null >/dev/tcp/"$ipnetwork"".""$i"/"$port"
   then
     echo "$ipnetwork"".""$i":"port"
   fi
done
```


```
#!/bin/bash

ipnetwork=$1
dns=$2

echo "Ip resolution for ""$ipnetwork"

for ((i=1;i<255;i++));
do
   nslookup $ipnetwork"."$i $dns | grep -i "name"
done
```

***
# Trouble shooting