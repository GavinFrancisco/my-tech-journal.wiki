# Class activity description

In this class activity, we focused on using command line injection in order to run malicious code against a web server.

***

# Working notes

For starters, we created another php page within our web server called grepper.php which greps the given word from Rockyou.txt.

<img width="486" height="316" alt="{A424CC8E-47CB-4E2C-BE0C-F7A428818ED9}" src="https://github.com/user-attachments/assets/c967bfd7-426f-48d7-8170-dc70383b7179" />

With the website running, we can see its grepping the given word just fine!

<img width="622" height="473" alt="{18B7C596-6118-4A2B-A118-BFEC30FD72B2}" src="https://github.com/user-attachments/assets/d4803213-e1e7-4801-a26e-b337d04cf645" />

To abuse the POST system on php, we can mimic another line causing it to run our injected command. If we have our basic text end with a ; then our injected code we can mimic a line within the script. For example, `balrog; ls -al /` will run `cat /usr/share/wordlists/rockyou.txt | grep balrog; ls -al /` which cats our balrog but also displays all root level files too as seen below.

<img width="624" height="541" alt="{46447090-33FD-44D3-ABA4-B6DA1F616AD0}" src="https://github.com/user-attachments/assets/15892b26-fffd-4c16-8b25-dfa64195b7b1" />

<img width="583" height="661" alt="{6333213D-0946-47EB-8E27-FA302DFF2981}" src="https://github.com/user-attachments/assets/268f362e-3d76-4257-9f98-bedb2795dad6" />


***

# Trouble shooting