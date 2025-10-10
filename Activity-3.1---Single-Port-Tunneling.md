# Class activity description

In this class activity, we learned about port tunneling and how we can use it for our targets. 

***

# Working notes

Now that we have our target box, we can sign into it and start a webserver. Doesn't need to be fancy, just something we can target! Once created, we can make a forwarding tunnel using the command `ssh -N -L 0.0.0.0:9111:10.0.17.200:4001 gavin.francisco@cyber.local@10.0.17.200` and doing a curl in another tab.

<img width="627" height="259" alt="{2F47CE9B-C07B-4766-99A4-A934111ABA2D}" src="https://github.com/user-attachments/assets/6bf822f2-ac75-47a3-a986-171c04bf1a92" />

Our next task is creating a reverse tunnel, which we can first do by creating a listener on the box and remoting in.

<img width="580" height="161" alt="{B973C884-B204-4438-A7E5-2ADDEDEF387B}" src="https://github.com/user-attachments/assets/7913dc8c-3540-4b26-80b0-eb01e1f31de8" />

Once in the target's box, we'll create a throwaway user (throwaway2) and start a keypair. We'll now create the same user in our box, copying over the public key and creating a keychain with it. Once the keychain is paired, we will first open a new tab and start back up our webserver, then run the command `ssh -o StrictHostKeyChecking=no -T -R 7001:localhost:7890 throwaway2@10.0.17.104 -i throwaway2`. Finally we can now curl a local host and our port and get our content.

<img width="750" height="300" alt="{79F4911F-FA5D-4082-A305-135F5C9796E9}" src="https://github.com/user-attachments/assets/72b80888-8d13-49b8-93ee-8071e63bc937" />

***

# Trouble shooting
