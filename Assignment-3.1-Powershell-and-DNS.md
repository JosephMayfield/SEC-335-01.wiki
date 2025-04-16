## Assignment 3.1 Powershell and DNS

Consider the following powershell one liner. We are asking the DNS Server on 192.168.4.4 to resolve the IP Address 192.168.3.100.  It turns out this is the instructor's PC in FOSTER 202.

![image](https://github.com/user-attachments/assets/0d28f561-ba23-4916-bf62-06bede5de32c)

Extend the one liner by creating a powershell script that takes a network prefix, the dns server to use (one of the cyber.local dns servers).

## Deliverable 1. Provide a screenshot similar to the one below showing the program run against the foster subnet. The simplistic run shown here, just increments the octet in the 192.168.3.0/24 from 1 to 254.

Powershell Script

param (
    [Parameter(Mandatory)]
    [string]$NetworkPrefix,

    [Parameter(Mandatory)]
    [string]$DNSServer
)

1..254 | ForEach-Object {
    $ip = "$NetworkPrefix.$_"

    try {
        $dns = Resolve-DnsName -Name $ip -Server $DNSServer -ErrorAction Stop
        Write-Host "Found: $ip → $($dns.NameHost)"
    } catch {
        # No output for unresolved IPs
    }
}

## What the Script Does


This script checks every IP address in a local network (from .1 to .254) to see if it has a hostname registered in DNS.

You give it two things:

The first part of the network (like 192.168.1)

The DNS server to ask (like 8.8.8.8)

It then goes through all the IPs like 192.168.1.1, 192.168.1.2, up to 192.168.1.254, and for each one, it asks the DNS server:

“Do you know the name of this device?”

If the DNS server gives back a name (like printer.office.local), the script prints it out.

If not, it just skips it quietly.

So basically — it’s a tool to find out what devices are on a network and what names they have, according to the DNS server.

(Deliverable 1) Successful run of DNS resolver script 

![image](https://github.com/user-attachments/assets/88fc6fa4-3e37-4f48-900d-c4a71f6f539f)

Deliverable 2. Provide a screenshot similar to the one below that shows your directory structure and the source code of your powershell dns resolver. Alternatively, you can provide a link to your one liner in your github documentation.

![image](https://github.com/user-attachments/assets/d0cb4249-f352-4cbc-8fd3-8c67b650fa36)

