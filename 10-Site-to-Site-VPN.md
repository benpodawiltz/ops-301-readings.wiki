# What is a Site-to-Site VPN?
> A site-to-site virtual private network (VPN) refers to a connection set up between multiple networks. This could be a corporate network where multiple offices work in conjunction with each other or a branch office network with a central office and multiple branch locations. 

1. Site to Site VPN useful for businesses  with resources housed on primary network
2. Including email, data storage, or operational hub of an application essential to company business
3. VPN can give all sites full access to the application - as if it were within physical facility
4. First present in original ARPANET and initial uses of TCP/IP protocol
5. Site-to-site networks predated the internet with private network and TCP/IP
6. Mask IP address and surf internet more safely
7. VPN - more secure, encypted connection - private VPN top choice for  individual users
8. VPNs designed for one does not meet the needs of orgs
9. VPNs for single user could not handle terabytes of data

**Understanding VPN and Its Types**

## Remote Access VPNs
1. Refers to a temporary connection set up between two or more users and central location
2. Common for an org to utilize VPN - avails security positioned at gateways at each end of the VPN
3. Beneficial for remote workers and workers on the road
4. Intranet-based site-to-site = connects more than one local area network (LAN) to form a wide-area network (WAN)
5. Useful tools for combining resources housed in disparate offices securely
6. Extranet-based site-to-site = used by two or more different companies that share certain resources but keep some other data private

## How to Create a Site-to-Site VPN
1. You need a VPN gateway that secures data traveling back and forth
2. Make a tunnel that connects two networks you need three component:
    * A base network in one location
    * A satellite network in another location
    * A tunnel with security gateways on each end

3. The tunnel protects the traffic flowing through the internet connection from being accessed by people using the physical network

> Here is how it works: the first gateway the data meets as it enters the tunnel will encrypt the data. The encryption keeps each data packet safe from users, devices, and malware that could seek to corrupt, steal, or compromise it in some way. 

> As the data arrives at its destination, it meets the other gateway. This decrypts the data so the network on the other side can read it. Entities in the physical internet the data has to travel through while encrypted will not be able to read it. The data will remain unreadable without a second gateway to decrypt it for the receiving network.


## Creating an MPLS Site-to-Site VPN
1. MPLS site-to-site VPN depends on infrastructure made available by VPN provider
2. Labels that route data packts instead of IP addresses. 
3. Nodes are designed to interpret the labels and send the data packets directly to the next destination
4. This enable you to make direct links betweeen the nodes
5. MPLS aviods the extra routing

## Why Implememnt a Site-to-Site VPN
**In some cases, IPsec is sufficient for communication between two or more locations**
1. However a company may decide to  use VPN connections:
    * The number of locations
    * Business size
    * The distance between each location
    * The resources the locations have to share with each other


## 5 Key Components of a Site-to-Site VPN
1. Watertight Security - authorization, authentication, and administration. 
2. Ease of Operations - Users should have freedom to access the VPN using a web browser. Network admin functionality - manage remote locaitons
3. Simple and Secure Scalability - Add a new site, user, office, or partner organization in minutes
4. Business Continuity - VPN lets you leverage remote access immmediately after an emergency has been identified
5. Flexible Deployment - power to deploy a new solution across a broad network of devices at various physical locations

## Benefits of Mangaged VPN Services
1. Scalable solutions that lets you add locations anywhere in the world
2. Maintaining and operating VPN can use valuable resources, MSP can provide the service and free up those resources

Source: https://www.fortinet.com/fr/resources/cyberglossary/what-is-site-to-site-vpn