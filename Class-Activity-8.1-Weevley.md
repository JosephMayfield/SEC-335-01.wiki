# Wireshark Capture Of Traditional Webshell

* Start up wireshark
* Run the command to get the dump of etc/password

`sudo curl http://10.0.5.25:80/upload/simple-backdoor.php?cmd=cat+/etc/passwd`

## Deliverable 1. Provide a screenshot that shows the relevant TCP stream similar to the one below. Create a capture filter on port 80 when able. 

![unnamed (4)](https://github.com/user-attachments/assets/f7a91155-7cb1-4338-b2ac-5ceb7aed4d54)

This packet in Wireshark shows my GET request attempting to retrieve the /etc/passwd file from the server.

![unnamed (5)](https://github.com/user-attachments/assets/e0c9db04-1faf-46f5-805e-41b71b505e69)

The following packet in Wireshark is an HTTP 200 OK response, indicating that the server accepted my request and returned the contents of the /etc/passwd file

![unnamed (6)](https://github.com/user-attachments/assets/90831686-7dd6-4e3c-913b-e94d834ad735)

In Line-based text data you should be able to see the dump in the dropdown!

![unnamed (7)](https://github.com/user-attachments/assets/62dd6881-f25d-4ef4-b09d-57af47fde61f)

Dump of /etc/passwd 

## Deliverable 2. Investigate weevely (a tool in kali). Create a php agent that is uniquely named, upload the agent to pippin and carry on a session.

![unnamed (8)](https://github.com/user-attachments/assets/5a36d132-1611-446a-8bc1-2fe60ffed2f3)

Generate Weevely Agent 

`sudo weevely generate <password> <file.php>`

![unnamed (10)](https://github.com/user-attachments/assets/556342b6-4691-4c91-83ef-c621b3cf416c)

## Generating The Weevley Agent

![unnamed (9)](https://github.com/user-attachments/assets/10dccf34-45d0-4797-a16d-f07bcda8a49d)

Contents Of The Php File

## Deliverable 3. Show a dump of /etc/passwd on wireshark. Make sure to use a capture filter for port 80. 

Wasnt able to get passed this deliverable ran into issues. 

