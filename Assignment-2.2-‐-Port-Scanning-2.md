## Assignment 2.2 Port Scanning 2
![image](https://github.com/user-attachments/assets/fb45ad3f-e7b5-4076-9e5a-c7f90643da59)

## ICMP and Windows 10 

# Deliverable 1. Observe and repeat the following interaction between kali and your win10 system (substitute your IP addresses).
Determine your Windows 10 IP address (.131 in the example)

Ping Windows 10 from Kali (it should fail)

Ping Kali from Windows 10 (it should work) Use the 10.0.17.x address!

Wireshark on eth0 (not wg0) using a capture filter for your windows host ip address

nmap against tcp/9999

results indicate filtered

display your wireshark capture; there should be an ARP request (this is how the host was found, not ICMP!)

PING FROM WINDOWS MACHINE (below)

![image](https://github.com/user-attachments/assets/dccd6e82-2113-4a24-8c02-9bf03b5f8220)

Ping from kali machine using windows IP and wireshark showing ARP request (below)

![image](https://github.com/user-attachments/assets/c4396647-de06-4949-9e0c-79f0e0d6dd2e)

Failed ping to windows and sudo nmap scan (below)

![image](https://github.com/user-attachments/assets/beebd5d7-9c52-4182-b3d4-a243568a8659)

## Nmap Service Identification

Nmap uses a simple text file to make an initial guess as to the service. As you see above port 9999 is associated with the abyss services. Don't read too much into that. The following screenshot shows you why

![image](https://github.com/user-attachments/assets/2c37feee-4718-4f8c-9b70-f0df22d960e5)

## Remote Desktop

# Deliverable 2.  Figure out how to enable Remote Desktop Services on your windows 10 system using the gui, powershell or the command prompt and conduct an nmap scan against the rdp tcp port from your kali system.  Show the nmap command and results similar to the one below. 

Go to settings > System > Remote Desktop > enable

![image](https://github.com/user-attachments/assets/5d62c2d3-4668-4760-ac2b-7b0951c576df)

` sudo nmap -p 3389 10.0.17.57 `

3389 is the rdp port

Nmap scan of the remote desktop port (below)

![image](https://github.com/user-attachments/assets/bb39820c-6a63-47d9-a148-51bb3a0f7c5b)

# Deliverable 3.  On Kali, make sure xfreerdp is installed and figure out how to initiate an RDP session to your windows box.  Provide a screenshot similar to the one below.

` sudo apt install freerdp `

` sudo apt list --installed ` 

![image](https://github.com/user-attachments/assets/a45a03f2-3606-4d41-8056-51eb47b47990)

Successful Remote desktop into the windows machine (below)

![image](https://github.com/user-attachments/assets/79b34521-a1ef-4e41-9028-e530d8a56287)

## Version Detection

# Deliverable 4.  Add the -sV flag to your previous nmap scan against rdp on windows 10 and provide a screenshot similar to the one below (include your nmap command).  You will note a bit more verbiage than seen without the flag.

![image](https://github.com/user-attachments/assets/8325b897-abf7-41a5-8f66-563d58e44ba0)

# Deliverable 5.  Replace -sV with -A to attempt to derive more information on the host and exposed service.  Provide a screenshot similar to the one below.  You will notice that the rdp-ntlm-info script provides a good deal of information (1) and that the OS detection output is not very accurate at all.

Nmap scan with -A flag (below)

![image](https://github.com/user-attachments/assets/9da9a4e4-8d5b-4ca8-8a07-28815c9f13aa)

# Deliverable 6.  Run an nmap scan against your windows 10 system.  Only target tcp ports 1-6000.  Provide a screenshot showing your command and output.

nmap scan of ports 1-6000 on windows host (below)


![image](https://github.com/user-attachments/assets/519b337d-87e5-425f-a166-adf8abb30235)

# Deliverable 7. Rescan ports 1-6000.  Provide a screenshot similar to the one below that shows your command and results.  You will note that 3 new ports have been exposed.

![image](https://github.com/user-attachments/assets/2f7ae901-0c02-44fe-be78-d8bd66bc5ddd)

# Deliverable 8. Figure out how to run a version scan against only the ports exposed above.  Provide a screenshot showing your nmap command and the output similar to the one below.

![image](https://github.com/user-attachments/assets/0a6eeb74-2106-4111-987c-f5698aac277f)

nmap scanning specific port (below)

![image](https://github.com/user-attachments/assets/4486e25f-0fbe-4b23-9846-099e8082331a)

# Deliverable 9. Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan. Provide a screenshot showing your command and output similar to the one below. You will notice we have smb and netbios related information.

first part of nmap scan (below)

![image](https://github.com/user-attachments/assets/fc1a33d8-cdcd-4b8a-bcdb-43a85b2e78b0)

traceroute of nmap scan (below)

![image](https://github.com/user-attachments/assets/d2966dbb-229d-4e90-b3a3-5d20bcce8fca)



























