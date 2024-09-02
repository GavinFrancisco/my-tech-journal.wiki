#  Class activity description 
In this class activity, we stayed in our groups and selected a website that we'd use to find out as much as we can using passive recon skills. 

***

# Notes
Team members: 
Elizabeth, Jared, Gavin, and Annabel

Domain: https://www.vermontflannel.com/

### Step 1: Use theHarvester of Kali, to `gather as much info as you can about your organization using passive techniques (no DNS options): You can use theHarvester where -d defines your domain and -b defines the source. 

- This screenshot is showing the command I used, pointing at the domain vermontflannel.com and limiting the search to 500 results. Its also asked to search all possible sources.

![image](https://github.com/user-attachments/assets/05aa1d15-c1bd-45a4-b972-57f591f9f6ee)


- These two screenshots show all of the information we found using theHarvester.   A lot of host systems and IPs as well as some public emails associated with them.

<img src="https://github.com/user-attachments/assets/7b5cf566-abb2-44c0-ad4d-592b55ac3235" width="250" height="250">
<img src="https://github.com/user-attachments/assets/3073e1c3-f397-4df4-a149-9d1e4e2058c7" width="250" height="250">


### Step 2: Make a list of all websites identified in your recon so far. Use Netcraft.com to generate site reports for those sites

https://sitereport.netcraft.com/?url=https://www.vermontflannel.com 

![image](https://github.com/user-attachments/assets/7eb0ec88-51c0-4924-8b33-54347d88c67c)


After analyzing the main website I researched some of the connected websites.
http://de.vermontflannel.com/ 

This website is under the IP address 172.67.181.137 but shares the same domain and domain registrar. It was first seen in October 2021

### Step 3: Metagoofil is a script that runs on Kali to find and download public documents (e.g. pdf, docx) for a given domain.  Then, the script Exiftool can be used to analyze the metadata for interesting information such as dates, authors, version #'s, and e-mail addresses. 
	
Our domain didn’t seem to have access to any public files. So I used kali.com as an example solely for this question.

![image](https://github.com/user-attachments/assets/f582d10b-0167-4ab4-ba06-d5dd189ec1db)

This shows the downloaded PDF files within my main directory, as well as a directory housing the txt file containing all PDF links.

![image](https://github.com/user-attachments/assets/3e9252f2-3ddb-4cbd-b172-e00348944a34)

This is the result of one of the PDF files being ran through exiftools

### Step 4: Explore Google Hacking resources such as (to see what additional information you can collect): What else can we find out?
Vermont Flannel is owned by USA Brands, whose CEO is Joe Van Deman.
Owners: Mark and Linda Baker
Using the website builtwith.com I was able to gather the following information:
	Address: East Barre 05649 VT United States
	Product SKU: 280+
	Connected websites:

Phone number: 
- +1 800-232-7820
- 802-497-2433
- 802-367-3531

Emails: 
- [emily@vermontflannel.com](mailto:emily@vermontflannel.com)
- [info@vermontflannel.com](mailto:info@vermontflannel.com)
- [manchester@vermontflannel.com](mailto:manchester@vermontflannel.com) 


### Step 5: Compile notes for further recon
In terms of security, Vermont Flannel has 10 store locations, and Vermont Flannel has a few warehouse locations in the US. But that information is not publicly available. The headquarters are in Barre, Vermont. 
Using LinkedIn, I compiled a list of people to target using social engineering. The company is relatively small, making it harder to social engineer. The owners are  Mark and Linda Baker. It would be easier to target a newer employee in the company.

When investigating an organization some of the areas investigated include:
1. Networks to scan:
   - The organization's external-facing IP addresses and network ranges
   - Scan for open ports and potential vulnerabilities on their network
   - Investigate any exposed network devices (routers, firewalls, etc.)
2. Systems to scan:
   - Scan for known vulnerabilities and outdated software
   - Examine the security posture of workstations and endpoints
3. Data on applications
   - Review organization's website and APIs for vulnerabilities
   - Identify if SQL injection,XSS, or other pen-testing methods will be possible
4. Data on security systems:
   - Identify any gaps or misconfigurations in the security infrastructure
   - Assess the effectiveness of the organization's incident response capabilities
5. Individuals to target (social engineering):
   - Gather information about the organization's employees 
   - Identify potential targets for social engineering attacks like IT staff using phishing techniques