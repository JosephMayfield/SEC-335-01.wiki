# What Is Going On
10.0.5.21 has a listing of bios that can in turn be used in information gathering. If successful, you can gain access to hidden resources and possibly a login or two.

## Check to make sure SSH works 

![image](https://github.com/user-attachments/assets/984356ca-3e7b-437b-8ecc-b9000612e5d5)

# NSLookup 

## Deliverable 1. Provide a screenshot that shows the lookup and reported hostname.

![image](https://github.com/user-attachments/assets/db6a4ac4-d984-43bb-8ed1-5c33733141ad)

# Target: 10.0.5.21

## Deliverable 2. Using what you have during the reconnaissance modules, run a scan to determine any listening TCP services to include the service versions. Provide a screenshot of both your command and results.

![image](https://github.com/user-attachments/assets/7cc22dec-d966-4152-a342-4b0c8a85de53)

`nmap -sV 10.0.5.21`

 Scan results:

Port 22/tcp is open and running OpenSSH 8.0

Port 80/tcp is open with Apache HTTPD 2.4.37

Port 9090/tcp is closed, previously identified as zeus-admin

Deliverable 3. Let's see if we can get a little more information on your website such as hidden directories. Research the dirb command and run it against the webserver.  Turn off recursion.   Provide a screenshot of anything secret you've found.

`dirb http://10.0.5.21 -r `

-r turns of recursion

![image](https://github.com/user-attachments/assets/0b2b2d50-1f4b-4af9-8e61-56cd78cbe24a)

## Deliverable 4. Provide a screenshot that displays a prompt when attempting to access a protected directory.

![image](https://github.com/user-attachments/assets/c79da0a4-d41c-40e8-9f76-485e462a2bdc)

## Deliverable 5. For at least 3 shire staff, bypass authentication on the protected directory using the tool of your choice. Provide screenshot(s) showing the tool execution and the guessed password. (Make sure you validate all of these work)

![image](https://github.com/user-attachments/assets/e328ca55-d8dc-46a9-b341-344aaad7bf13)

![image](https://github.com/user-attachments/assets/19c38fc2-933c-4d2b-b8a3-2d6bc642f48b)

![image](https://github.com/user-attachments/assets/c533a4e6-0e82-4db8-ae8e-a98f40ea5324)

Sure! Here's a simpler version:

## Deliverable 8: I had a hard time with Deliverable 5. My wordlists kept giving really big results, and I didn’t know how to make them smaller at first, but I eventually figured it out. SSH also wouldn’t work on my system, and I’m not sure what the issue is.

















