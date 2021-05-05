# Understanding Network Data Deivery: Layers 2 and 3 of the OSI Model

1. Open Systems Interconnection (OSI) model is a series of layers through which computers systems use to communicate.
2. Network layer = layer 3
3. It is responsibile for packet forwarding, including routing through immediate routers.
4. Data Link layer, or layer 2, protocol layer that transfers data between nodes on a network segment across the physical layer or host's physical address.
5. Divided into two parts: MAC and data link sublayers detaling addressing and the layout of data frames
6. Layer 3 includes a host's logical address

## What are the Seven Layers of the OSI model?
1. Physical
2. Data Link
3. Network
4. Transport
5. Session
6. Presentation
7. Application

### Media Address Control (MAC) Sub Layer
1. MAC or physical addressing provide an effective method of moving data across a small community of computing device where routing traffic is not required.
2. LAyer 2 switches handle traffic distribution that learn the MAC addresses of the computers connected to the ports on the switch.
3. Switches then send packets from the sending computer directly to the receiving device.
4. Consists fo a series of 12 hexadecimal numbers. 
5. First 6 are useful in identifying manufactirer of the network interface card.
6. Last 6 are assigned by the card manufacturer, providing a unique scheme.
7. Avoids the possibility of having 2 computers on the same network with same physical addresses


### Data Link Sub Layer
1. Layer two function is to establish protocols that relate to the structure of the data frames that are on network for data transmission.
2. Each frame includes MAC source/destitination of intended recipient. 
3. Broadcast MAC address = FF:FF:FF:FF:FF:FF to all local network
4. As networks grew, network traffic increases and congestion became a problem a second layer of addressing designed to facilitate the connecting of two or more networks became necessary thus the data link sub layer was born.

## Understanding the OSI Layer 3
1. Networking layer - provides the structure relating to how data can be efficiently transferred from one network to another.
2. Functioning at layer 3 requires the creation of an outside envelope over the layer 2 frame, that includes the layer 3 adddress of the sender of the packet along with the layer 3 address of the recepient.
3. Layer 3 addresses are divided that identifies a specific network address and a aspecific host or group.
4. When a recipient's network address is different from the sender;s network address, packets are directied to the network's router for delivery handling.
5. A portion of an Ip address is allocate for both netuwrk and host indentification.
6. Devices on same network will be able to communicate effectively at layer 2. 
7. Devices on different networks will communicate by directing their output data to routers that will be charge with the responsibilities of delivery.

[Source: https://www.comptia.org/blog/layers-2-and-3-osi-model]


# What is WireShark and How it is used?
> The go-to network packet capture tool

1. Help capture network packets and display at granular level
2. Real time or offline analysis
3. For network analysis and root cause of problems

## What is Wireshark?
> Network protocol analyzer - an application that captures packets from a network connection.
1. Most often used packet sniffer in the world. 
2. Packet capture: listens to network connection in real time and grabs entire streams of traffic
3. Filtering: capable of filtering live data.
4. Visualization: can see entire conversations and network streams.
5. Not unlike spelunking, rappelling into a cave and hiking around. 

## What is it used for?
1. Troubleshooting networks.
2. Cyber security professionals use it to trace connections, view contents of suspect network transaction and identify bursts of network traffic.
3. IT pro tool kit.

## When shoud Wireshark be used?
1. Safe tool - used by gov agencies, edu , corps, businesses, and nonprofits.
2. Teaching tool to learn network traffic analysis.
3. It cannot help a user who has no knowlegde of netowrk protocols.
4. Must understand 3-way handshake, TCP, UDP, DHCP, ICMP
5. It cannot grab traffic for all the other systems on the network. Can only be used between your local computer and the remote system its talking to.
6. It is not an Intrusion Detection System, does not have alerts nor warnings.
7. It cannot help with decryption.
8. It cannot tell you if a packet is a real ip address or not, due to IPv4 spoofing.


## Common Wireshark Use Cases
1. Home network with slow connectivity example:
2. A router thought a common destination was unreachable. 
3. IPv6 ICMP traffic analysis.
4. A black line indicates some sort of issue.
5. Router was not working properly based on analysis
6. TCP packets that is part of a transport layer security (TLS) conversation.
7. You can identify the version of the TLS browser.
8. Cannot allow you to read the encrypted data.
9. Often used for more complex network issues like retransmissions issues.

[Source https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it]