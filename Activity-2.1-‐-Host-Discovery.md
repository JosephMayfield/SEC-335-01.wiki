# Activity 2.1 Host Discovery

In this activity you are going to enumerate the hosts in our target network 10.0.5.0/24 using various techniques beginning with "living-off-the-land techniques" and then by adding tools to the mix.  You may work with your teammates to come up with the solution but you will execute the solution in your own environment and submit your own results as deliverables.

There are live systems on 10.0.5.2,21,22,23 (there may be some more as well).
Use Wireshark on Kali to begin capture on the eth0 Go ahead and manually ping 10.0.5.21 and make sure to capture the ICMP echo request and reply.

## **Ping**
## Deliverable 1.  Provide a screenshot similar to the one below that shows 1 outbound ping and the captured request and reply.

![Del 1 2 2](https://github.com/user-attachments/assets/253b58f1-2c61-4aa1-b50a-6b171bd3d0aa)

## Deliverable 2.  Collaborate with your teammates from Module 1 to write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt.  Submit a screenshot similar to the redacted one below that shows either your 1 liner command or source code, followed by a cat of sweep.txt.

# **Hints**

1 Ping
Set timeout to something low
Look for unique text in a positive response
Pull the IP out of that response (grep, cut and or awk might be useful)
Append the IP to sweep.txt

![Del 2 2 2](https://github.com/user-attachments/assets/05974b79-9d09-426b-b828-870ca024f21b)

## **Fping**
## Deliverable 3.  Now, do the same thing with fping.  Investigate the switches that allow you to provide a range of ip addresses as well as reporting the "up" hosts.  You may need to throw out error messages.  Provide a screenshot similar to the one below.

![Del 3 2 2](https://github.com/user-attachments/assets/87f2a1f9-225c-4686-bf0c-d3b51cb8b45e)

## **NMAP**

## Deliverable 4.  Use nmap's -sn switch to scan 10.0.5.21, it should report that it is up.  Execute nmap with this exercise.  Capture traffic on eth0 using Wireshark.  Provide a screenshot of your Wireshark output.

![Del 4 2 2](https://github.com/user-attachments/assets/afb5b71d-3b38-4d03-9358-16d85133070b)

## Deliverable 5.  Closely examine What destination ports and protocols were used in the use case?  What observations do you have when comparing this to the ping and fping tests?

Destination Ports:10.0.17.49, 10.0.17.2, 10.0.17.49
Ping & Fping: None (ICMP only)
Nmap: None (if ICMP/ARP used) OR common TCP ports (80, 443, 22, etc.)
Protocols:
Ping/Fping: ICMP
Nmap: ICMP, ARP, TCP (if needed)

This shows that Nmap is more flexible, while Ping & Fping are limited to ICMP only.

## Deliverable 6.  Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep3.txt similarly to the code written for ping and fping.  Take a screenshot that shows the execution and output.

![Del 6 2 2](https://github.com/user-attachments/assets/eecde01c-ff6e-4611-ad31-211670bbf64a)

# Challenges

**Understanding the Syntax and Options:**

Nmap has many options and syntax variations. Ensuring you're using the correct flags, like -sn for a ping scan, and understanding their purpose could be confusing at first.
Network Accessibility Issues:

If you're scanning a range of IPs (like 10.0.5.2-50), network connectivity issues or firewall restrictions might block the scan. This can cause incomplete or incorrect results, making it hard to know if the scan was successful.
Output Formatting:

The output from nmap can be extensive, and extracting just the relevant information (such as the list of IPs) can be tricky. Using tools like grep and awk requires familiarity with text processing in the terminal.
Permissions Issues:

Running Nmap scans might require root or elevated permissions on some systems. Without the necessary privileges, you could encounter errors or incomplete results.
Handling Large IP Ranges:

Scanning a large IP range can take time, and managing the output effectively without overwhelming your terminal or causing timeouts can be tricky. Proper output redirection and ensuring the scan completes successfully without interruptions would be important.
Interpreting Results:

Even after successfully running the scan, interpreting the results, especially when dealing with multiple hosts or large networks, could be a challenge. Understanding which hosts are live or understanding error messages in the output requires some experience.
Creating a Visual Report:

When you need to produce an output like a report, making sure it’s formatted correctly in a text file (like sweep3.txt) and easy to read or parse could pose a formatting challenge.

