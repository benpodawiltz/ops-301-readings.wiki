# What is a Port Scanner and How Does it Work?
> A port scanner is a computer program that checks network ports for one of three possible statuses - open, closed, or filtered

1. Used for diagnosing network and connectivity issues
2. Attackers use for access points for infiltration and to identify what type of devices you are running on the network


## How does a Port Scanner Operate?
1. Sends a network request to connect to a specific TCP or UDP port and records the response
2. Sends a packet of network data to check the status - example: to check your web server you would check status of port 80 to make sure it is open and listening


## What is a Port?
1. A virtual location where networking communication starts and ends
2. Two types of network ports on each computer
    * 65536 x2 = 131082
    * TCP and UDP

3. Each computer has in Internet Protocol (IP) address
4. Send a packet to the IP address, the computer knows what port to route packet based on application or packet contents
5. Each service on the computer needs to "listen" on a designated port
6. Well known ports - first 1023 TCP ports - examples are FTP(21), HTTP(80), or SSH(22)
7. IANA reserves these to keep standardization
9. TCP ports 1024 - 49151 for services or applications and you can register them with IANA: semi-reserved
10. Ports 49152 and higher are free to use

## Port Scanning Basics
1. 3 Types of responses to network packet:
    * Open, Accepted - responses if there is anything it can do for you
    * Closed, Not for Listening - responses "This port is currently in use and unavailable at this time"
    * Filtered, Dropped, Blocked - The computer does not respond
2. Port scans occur early in the cyber kill chain during reconnasissance and intrustion
3. Attackers use scans to detect targets with open and unused ports to repurpose for infiltration, command and control, and data exfiltration or discover applications run on a computer to exploit a vulnerability

## Port Scanning Techniques
**NMAP is one of the most popular open-source port scanning tools available**

### Ping Scanner
1. ICMP request - replies = target is alive
2. Automated request of many ICMP requests to different targets
3. Administrators usually disable ICMP either on the firewall or on the router for external traffic
4. But leave open on network
5. Blocks scouting the network using ICMP
6. CONs- ping is a useful troubleshooting tool

### TCP Half Open
1. SYN scan - packets request a response from the computer and an ACK packer is a response
2. SYN > ACK > ACK
3. Scan is fast and hard to detect cause it does not complete the TCP three way handshake
4. Scanner sends SYN > notes the SYN-ACK response > never sends ACK > leaves target hanging
5. SYN-ACK responses are possibly open ports
6. RST (reset) response means port is close, but live computer
7. No response indicate SYN is filtered on the network

### TCP Connect
1. Same as Half Open but completes the TCP connection
2. CONS - one more packet is more noise on the network
3. Might trip an alarm since connection is complete
4. Targe systems more likely to log full TCP connection and IDS ysstems more likely to trigger alarms on several TCP connections from same host

### UDP
1. Slower but offere many exploitable UDP services
2. DNS exfiltration
3. UDP needs defense with same voracity as TCP
4. Works best for specific payload to target
5. ICMP unreachable= port is closed or filtered
6. Service running, and you get a UDP response=open
7. No response=port is open or filtered
8. DNS request to UDP port 53; no response=DNS server

### Diff between TCP and UCP 
1. TCP sends packets in order, w/error checking, verificationm and 3-way handshaek
2. UDP is connectionless - faster, just send the data (ie photos, video games)


### Stealth Scanning
1. Port scan with a packet and the FIN flag you expect no response 
2. If you get an RST the port is closed
3. Nothing back = port open
4. Firewalls are looking for SYN packets so FIN packets slip through undetected
5. X-MAS scan > FIN, URG, PUSH flags and expects and RST or no response
6. NULL packet = packet with no flags, response is RST or nothing
7. Don't usually show up in logs
8. IDS and Wireshark will catch these scans
9. MS OS - you will only see closed ports but if you do see an open port can assume windows machine

### Additional Scanning Techniques
    * Tcp ACK scan - to map firewall rulesets
    * Tcp Windows scan - differentiate open ports from closed ports
    * -scanflags - advanced user wants to send custom TCP flags in a scan, NMAP

> Port Scanning Tools
> 1. Nmap
> 2. Solarwinds Port Scanner
> 3. NetCat
> 4. Advanced Port Scanner
> 5. NetScan Tools


### How to Detect a Port Scan?
**Port scan could be attempts to scan your network for vulnerabilities**
1. PortSentry or Scanlogd
2. Netcat
3. Intrusion Detection Systems (IDS)

### Why Should You Run a Port Scan?
1. Proactively look for vulnerabilities
2. Good habit on a regular schedule
3. Review and audit ports for correct usage

### Implications of Port Scan
1. Some services or computers might fail from a port scan; moreso in internal systems
2. Attackers and Defenders both use port scans
3. Protecting perimeter is small part of overall defense strategy
4. Protect and monitor your data same as ports


Source: https://www.varonis.com/blog/port-scanning-techniques/


# Diversity and Inclusion Readings

## When Women Stopped Coding?

Summary: 
    - The narrative that "computers are for boys" came when early personal computers started showing up in homes. Women studying computer science started falling at roughly the same time. Often some families did not have personal computers at home so it delayed exposure for those who found computing through the classroom

    source: https://www.npr.org/sections/money/2014/10/21/357629765/when-women-stopped-coding

## Diversity in Tech Breakdown
Summary:
    - males make up the largest percent of the workforce 
    - ethnicially, whites make up the largest percent of the workforce
    - followed by Asian, then Latinos, and then Blacks
    - followed by Muli and Other catagories according to the table
    Source: https://informationisbeautiful.net/visualizations/diversity-in-tech/
## Why Diversity Matters
> Starts from the top down
1. Diverse teams are smarter and more creative - different ways of seeing problems to solve a problem
2. Diverse companies perform better - miss out on talent pool if no diversity from applicants
3. Diverse companies can better serve a diverse user base
4. Its the right thing to do

Source:https://www.usatoday.com/story/tech/columnist/2015/07/21/why-diversity-matters-your-tech-company/30419871/