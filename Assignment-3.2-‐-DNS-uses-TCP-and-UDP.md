## NMAP and TCP/UDP
Run Nmap against 10.0.5.22 so that both tcp/53 and udp/53 are checked.

What It Does:
-sS: Runs a stealthy TCP SYN scan — it’s quick and doesn’t complete full TCP handshakes.

-sU: Adds a UDP scan, checking services that don’t use TCP (like DNS).

-p 53: Targets port 53, which is commonly used for DNS (both UDP and TCP).

-Pn: Skips the host discovery phase and assumes the host is up — useful when ICMP ping replies are blocked.

![image](https://github.com/user-attachments/assets/446fcb7d-7629-4957-846e-3f6f34bf905d)

## Nslookup and UDP in Wireshark

### Deliverable 1.  Run nslookup against 10.0.5.21 using the dns server 10.0.5.22.  Provide a screenshot showing the traffic similar to the one below that shows your nslookup command and an indication the protocol is UDP.


![image](https://github.com/user-attachments/assets/6e4fdfe3-732a-482c-b4e6-3675f0993ec6)

UDP filter on wireshark showing resolved domain name

### Deliverable 2. Figure out how to coax nslookup to use tcp and repeat the lookup, continuing to capture packets to tcp/udp 53. Provide a screenshot similar to the one below that shows the modified nslookup command and the new packets. The illustration is also a reminder of why UDP is so efficient.

To make nslookup use TCP instead of the default UDP, you can run:

nslookup -vc 10.0.5.21 10.0.5.21

The -vc option tells nslookup to establish a TCP connection for the DNS query rather than using UDP, which is typically preferred for speed.

By default, DNS requests are sent over UDP since it’s faster and has less overhead, but TCP can be used when needed — like for larger responses or testing specific behavior.

![image](https://github.com/user-attachments/assets/3938a046-7c4e-4902-94a8-cde7ced56c7b)

### Deliverable 3. Change your capture so that you are monitoring eth0 using the same port 53 capture filter. Repeat the zone transfer from zonetransfer.me from Activity 3.1. Provide a screenshot showing the tcp stream of this transfer. (Yes, zone transfers use TCP)

Use the following command to attempt a zone transfer and save the results to a file:

`dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt1`

This sends an AXFR request (zone transfer) to the DNS server nsztm1.digi.ninja for the domain zonetransfer.me and stores the output in zt.txt1.

# PROBLEM WITH DELIVERABLE 3 Could Not Get The Command To Work Properly 






