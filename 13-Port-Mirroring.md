# How-to-capture-network-traffic? SPAN VS TAP
> Port mirroring, also known as SPAN or roving analysis -  method of monitoring network traffic which forwards a copy of each incoming and/or outgoing packet from one (or several) ports(s) or VLAN of a switch to another port where the analysis device is connected.

1. Can be managed locally or remotely
2. Admin selects one or several ports where the copies of packets will be sent (destination port)
3. Can include all packets in the port mirroring, or only the transmitted/recieved packets
4. In the latter, a packet going from first monitored port to another monitored port will be copied 2x to desitination port
5. The retransmission rates response times, etc will be affected on performance of analysis device
6. Port mirroring is inexpensive, flexible in quantity of traffic captured, and remotely congifurable

## Drawbacks:
    * Consume CPU resources while active
    * Risk of not receiving packets
    * With traffic congestion at the switch level, porty mirroring may drop some traffic
    (SPAN process does not have priority)
    * Better solution for long-term mirroring may be passive TAP an and Ethernet repeater ("hub")

## Advantages of port mirroring
    * Low cost (embedded in most switches)
    * Configured remotely - IP or Console port
    * Only way to capture intra-switch traffic
    * Can capture traffic on several ports at once


## Drawbacks of port mirroring
    * Not adequate for full-fuplex links (dropped packets)
    * Filters out physcial errors
    * Impact on teh switch's CPU
    * Alter time of the frame (impact on response time analysis)
    * SPAN has less priority than port to port data transfer

## How to capture network traffic: Network TAP
> Terminal Access Point - hardware device which can passively capture traffic on a network
1. Used to monitor traffic between two points in a network
2. If a physical connection (cable), a TAP may be the best way to capture traffic
3. TAP has at least three ports - A, B, and monitor port
4. Between two points -A and B- a single cable is replace with a double cable, one going to A and the other to B
5. TAP passes all traffic between points for connection
6. TAP copies the traffic to its montior port enabling an analysis device to listen
7. Commonly used by devices such as APS
8. Used in security applications - they are non-obtrusive, not detectable, deal with full-duplex and non-shared networks. 


## Advantages of TAPs
    * No risk of dropped packets
    * Monitor all packets (including hardwork errors)
    * Full visibility, congestion included

## Disadvantages of TAPs
    * May require two listening interfaces on the analysis device
    * Expensive
    * Cannot see traffic on intra-switch traffic
    * Not appropriate for the observation of narrow traffic range

    Source: https://accedian.com/blog/capture-network-traffic-span-vs-tap/