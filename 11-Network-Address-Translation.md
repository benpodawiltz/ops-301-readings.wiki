# Network Address Translation (NAT)
> NAT allows multiple devices to access the internet through a single public address. One or more IP addresses is translated into one or more global IP addresses and vice versa in order to provide access to the local host.

1. Masks the port number of the host with another port number in packet routed to the destination
2. Makes entries of IP addresses and port numbers in the NAT table
3. Generally operates on the router or firewall

## Network Address Translation working
1. "border" router, on perimeter, is configured for NAT
2. One interface in local (inside LAN) network and one interface global (outside WAN) network
3. local>NAT-converts-local-IP-address>global public ip address
4. Same in reverse: global>NAT-converts-global-IP-address>local
5. If NAT runs out of addresses in pool, packet dropped: ICMP unreachable packet to the destination

**why mask port numbers?**
1. Example: 2 hosts make request for same destination-same time, same port-when destination receives and then responds to request it will be unclear which host to send back to. Masking the port number allows the information to be stored in the NAT table so a single IP address can be used to respond to multiple hosts

## Nat inside/outside addresses
1. Inside =  addresses that must be translated
2. Outside = addresses which are not in control of an organization 
3. Inside local address - ip address assigned to a host on the local network, private ip address
4. Inside global address - ip address that represents one or more inside local IP addresses to the outside world. This is the inside host as seen from out side the network. The MASK if you will
5. Outside local address - actual IP address of the destination host in the local network after translation
6. Outside global address - outside host as seen from the outside network. IP address of the outside detination host before translation

### 3 Types of NAT
1. Static NAT - 1:1 mapping of single unregistered ip address will registered legal public IP address. Used for web hosting. (ex. if an org has 3000 devices buying 3000 public ip addresses very costly, instead, using NAT, the 3000 inside addresses can use the single outside public ip address for the iternet)
2. Dynamic NAT - unregistered ip address is translated into registered public ip address from a pool of public ip addresses. NAT is used when the the # of users who wants to access the itnernet is fixed. 
3. Port Address Translation (PAT) - NAT overload. Local ip addresses can be translated to a single registered ip address. Port numbers used to distinguish traffic. Cost effective as 1000s of users can be connected to the itnernet bu using only one real global public ip addrees

## Advantages of NAT
    * Conserves legally registered IP addresses
    * Provides privacy as the device IP address, send/receive traffic, will be hidden
    * Eliminates address renumbering when a network evolves

### Disadvantages of NAT
    * Tanslation results into switching path delays
    * Certain applications will not function while NAT is enabled
    * Complicates tunneling protocols such as IPsec
    * A router, network layer device, should not tamper with port numbers (transport layer) but does for NAT