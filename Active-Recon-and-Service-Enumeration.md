# Active Recon and Service Enumeration 

## Exploiting pippin.shire.org (10.0.5.25)

The objective of this lab is to identify and exploit vulnerabilities in the pippin.shire.org application. This will involve performing active reconnaissance, enumerating services, executing remote code, gathering valuable data (loot), and escalating privileges.

## Check for open ports 

`sudo nmap pippin.shire.org and sudo nmap 10.0.5.25`

![image](https://github.com/user-attachments/assets/822eb9c9-7e7f-4af4-b0ac-f10a5d1efd6d)

![image](https://github.com/user-attachments/assets/9c580032-3d28-4fee-8636-b5ea824ed6a5)

# Open ports:

22/tcp - ssh 

21/tcp - ftp 

80/tcp - http

## Scan for open ports and identify running services and their versions.

sudo nmap -sV -p 80 10.0.5.25

sudo nmap -sV -p 21 10.0.5.25

sudo nmap -sV -p 22 10.0.5.25

# Deliverable 1. Provide screenshots of open ports, their services, and their versions.

![image](https://github.com/user-attachments/assets/6b396e3c-02e8-4a13-b9b2-68dde0b493cb)

![image](https://github.com/user-attachments/assets/410cc11c-dc0f-452f-b399-06b248ab0404)

![image](https://github.com/user-attachments/assets/7a40e2e6-626e-4f12-9aef-f79928107bec)

# Browse to the site

![image](https://github.com/user-attachments/assets/372ef7f2-edeb-4215-b0c1-905e7bd27445)

# Attempt to SSH as admin to the site 

![image](https://github.com/user-attachments/assets/66b4face-8e61-4444-8da1-17aaa6a52154)

# Connect to server with FTP 

`ftp 10.0.5.25`

![image](https://github.com/user-attachments/assets/8f486b60-2c62-43dd-b544-e430d304b107)

# Deliverable 2. Provide screenshots of the services as they respond to client applications like web browsers and command-line clients.

# Deliverable 3. Have you found any of the services particularly interesting? Please explain using annotated screenshots and brief captions or descriptions.

I believe that FTP (File Transfer Protocol) presents a promising opportunity for exploiting the system. From what I can gather, if I am able to obtain the proper credentials, I would have the ability to upload files directly to the remote host. Additionally, I would be able to explore and view the directories and files on the remote system, potentially gaining access to sensitive or restricted data. By leveraging FTP in this way, I could take advantage of the file-sharing capabilities it offers, which could be crucial for executing further actions or gaining deeper access to the system. This makes FTP a significant avenue for exploitation, provided I can successfully acquire the necessary authentication details.

# Remote Code Execution 

## Log into FTP with anonymous user 

**User**:  anonymous

**Password**:  anonymous@domain.com

I looked up a certain way to login to ftp with an anonymous user and password 

here is how:  https://stackoverflow.com/questions/3936911/how-can-i-login-anonymously-with-ftp-usr-bin-ftp

# Deliverable 4. Upload a test file (give it a distinctive Safe for Work name) and provide proof that you've done so in the form of screenshots of commands and output.

# Upload a test file via FTP 

sudo ftp 10.0.5.25 

cd upload 

put Iwillputglitteronyou.txt 

![image](https://github.com/user-attachments/assets/262f9281-17f3-4d96-886e-d40d2d64af35)

Mine is the one underlined

# Deliverable 5. Provide evidence of remote code execution such that you can output the systems /etc/passwd file. How did you do this?  Are there any accounts of interest? (At this point you should at least have the privileges of the attacked service)

I uploaded a php backdoor called josephmayfield-backdoor.php to the ftp server. 

![image](https://github.com/user-attachments/assets/35f7d1c3-5e1c-4baf-8bb4-b3f0299c70dc)

# Testing our uploaded file in the browser

Since ftp allowed us to upload files to the server, we can use that to 

![image](https://github.com/user-attachments/assets/392141a0-7d5f-4eb3-b85a-4b530b45d78b)

# Deliverable 6. What did you find and how did you find it? Can you leverage this data to your advantage? 

![image](https://github.com/user-attachments/assets/ef8e11f3-4866-4250-b837-758a6d852682)

Since the FTP server was operating with root-level privileges, I used the get command to download all PHP files to my local machine. This approach allowed me to examine the files locally, avoiding the need to repeatedly reconnect to the FTP server in case the password or other important information was stored within one of the files.

I was particularly interested in the LocalSettings.php file, so I used the `cat` command to view its contents and examine the configuration settings it contained.

I happened to open this file and found the password, but I also could have just used grep with the word "password" instead of "peregrin" to find it.

The password can be found within the LocalSettings.php file.

![image](https://github.com/user-attachments/assets/6986b6db-b307-427f-a34f-d1f2c16d7ea0)

Deliverable 7. You should be able to get into pippin as an authorized user. Provide a screenshot showing your session and cat the user-flag.

![image](https://github.com/user-attachments/assets/8e1136e1-685f-487c-9e88-b7e3ffb5df92)

# Deliverable 8. Enumerate this internal data source to determine where and in what fields useful data might exist. You very likely learned about this system in SYS255,265 and SEC260. Break out your old notes and get on with it. Describe what you found. In the end, you are looking for a new identity and a credential.

Since we found information from the SQL database above, we should start by logging into the SQL database. 

mysql -u root -p 
SHOW DATABASES;

![image](https://github.com/user-attachments/assets/070fefc7-e924-4de9-9b3c-624faabed187)


USE mediawiki;
SHOW TABLES; 

![image](https://github.com/user-attachments/assets/ca39f2fa-6e30-4fd4-821a-5819b65ebc0a)


SELECT * FROM user

![image](https://github.com/user-attachments/assets/8da4ec8d-66f0-4dd7-88e4-4ae1a4f34fca)

Going back to the main directory, I catted the pippin_hash.txtfile to see what hash was inside. It was the same hash that I found in the SQL database! 

![image](https://github.com/user-attachments/assets/6a158f31-6113-48f5-8994-2bca15f4cbd2)

# Cracking The Hash!

sha512:30000:7zMbdjXKrFDDq4CRF5q9ow==:49ImFWdWRVz2dCDsJPj+P0Xovz153VenjKk7npuK7u5xgo21IUh+eY0QH8fQxdH/Cjx3zxZyQcfNChAnP11GNg==































































