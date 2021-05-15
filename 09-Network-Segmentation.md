# What is Network Segmentation and Why it Matters?
> Definition: when different parts of a computer network, or network zones, are separated by device like bridges, switches, and routers.

### Key Benefits of segmentation;
    * Limiting access priviledge
    * Protecting the network fro widespread cyberattacks
    * Boosting network performance by user reduction in specific zones


## Why is Network Segmentation Important?
1. If an attacker penetrates your firewall in a phishing attempt - Systems and services need to be isolated from one another to prevent a small breach from becoming a massive incident that leads to data breach
2. Creating segmentation deters hackers creating 'deadends' in a 'garden maze' forcing the hacker to retreat and find another way in. 
3. The more complex an environment; the more difficult the target. Hackers can be detered and look for an easier target.

## Types of Network Segmentation
> Think about different types of of users and data you have and who needs acces to what.

1. Users - a network to themselves. Least priviledge user? Quantity of admins with full access? ACL for users in the network with access permission will create a network segmentation.
2. Screened Subnet - You want to seperate thngs the public can access from you LAN and internal data that needs to be protected. Subnetworks that expose externally facing systems.
3. Guest network - Guest wifi should be seperate from corporate wifi. Includes residential routers!
4. It Workstations - dev network zone for IT. Where IT staff does non-adminsstrative work and should be segmented for testing.
5. Servers by Department - Create a public and private drive and then segment access on the private drives to those with each team or department. This can limit the crawl of malware.
6. VoiP/Communications - com systems on thier own network zone boosts performance and enhances quality. In Network security this network will become more of an attack surface as companies move coms to SaaS.
7. Traditional Physical Security - Cameras, Ids, scanners, etc on their own network zone.  Physical breach can be more harmful than a digital one. 
8. Industrial Control Systems - HVAC, as an example, should have 2 factor authentication and segmentation
9. Customer Database - compliance requirements, customer databases need to be secured more intently than your print server. PCI-DSS, HIPPAA, HiTRUST, FINRA, GDPR and other legislation will determine levels of sementation and cybersecurity that would be best practice in terms of implemetation.

***Recomended - intrustion detection and intrusion prevention system tools to monitior your internal network zones just as you would to monitor public-facing zones***

## Who Needs Network Segmentation?
1. Anyone running internal systems, physical or virtualized
2. The more complicated the architecture, the more important the segmentation
3. "Flat network" a network with fewer switches, making it easier for lateral movement for a hacker
4. No subsitute for network segmentation

## Benefits of Network Segmentation
    * Damage control and limitation via smaller attack surface
    * Improved access control for external/internal security
    * Reducing attack plane and scope of compliance requirements
    * Improved performance
    * Better analytics around monitoring, network access, and devices
    * Endpoint device protection

_Boost you overall security policy by limiting access priviledges_

#Source: https://www.comptia.org/blog/security-awareness-training-network-segmentation

###############################################################################

# CIDR Block Notation Explained in 2 minutes

> CIDR notation is a way of representing a CIDR block, which is simply a range of IP addresses. When you create a network, the aim is to make sure there are enough available IP addresses for your use case, without making the CIDR block too large and wasteful.

1. IPv4 address is a four 8-bit decimal numbers or octets separate by dots 127.0.0.1
2. An 8-bit number in decimal system range 0-255
3. All four octets=32 bits
(0.0.0.0-255.255.255.255) in CIDR this full range would be represented as 0.0.0.0/0 The digit after the / eqauls the *mask*
4. 10.0.0.0/16 (32 x .5 = 16) Half the bits for the mask are used
5. Range of 10.0.0.0. - 10.0.255.255
6. First two octets = 16 bits are masked and do not change
7. CIDR Block gives us 65536 or 2^16 IP addresses
8. 10.0.0.0/17 would give a range of 32,768 or 2^15 IP addresses
9. The larger the mask, the smaller the range
10. 10.0.0.0/24 gives a range of 10.0.0.0-10.0.0.255 or 256 or 2^8 IP addresses
11. Use a subnet table and practice with a CIDR calculator 

#Source: https://medium.com/@acropoiesis/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15
