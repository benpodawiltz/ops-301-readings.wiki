# VirtualBox Network Settings: Complete Guide
> Virtual machines must be able to connect to physcial and virtual networks with virtual network adaptors

## Virtual Netowrk Adaptors
1. Each VM can use up to 8 virtual network adaptors referred to a network interface controller (NIC)
2. Four can be configured in GUI & all Eight can be configured VBOXManage modifyvm command
3. VBoxManage is a command line management tool of VirtualBox that can be used for configuring all VirtualBox settings including VirtualBox network settings
4. VM > Settings > Network > 4 adaptor tabs
5. One enabled by default, Hit _Advanced_ to expand VB network adaptor settings

## Types of Virtual Network Adapters in VB
1. AMD PCnet-PCI II(Am79C970A) - Based on the AMD chip and used in many situations. Can be used for older WIN OS as newwer WIN 7,8, 10 do not contain a built-in driver for this adaptor
2. AMD PCnet-FAST III - supported by almost all guest operating systems that can run on VB. GRUB (bootloader) can use this adapter for network boot
3. Intel Pro/1000 MT Desktop - works with Windows Vista and newer Windows Versions Most Linux distros as well
4. Intel Pro/100 T Server - WIN XP recognizes this driver w/o installing additional drivers
5. Intel Pro/ MT Server - useful to import OVF templates from other platforms and can facilitate import process
6. Paravirtualized Network Adaptor - special case. A guest OS must provice special software interface for virtualized environments.
7. Industry standard virtIO network drivers are support by VB. Part of KVM project and are open-source. Available for Linux with Kernel 2.6.25 or later and Windows including 200, XP, and Vista

***Jumbo Frames Support***
Ethernet frames that can carry packets which size mre than 1,500 bytes
Intel Virtualized adaptor and configure to work in bridged mode

## VirtualBox Network Modes
1. Each adapter can be seperately configured to operate in a different mode
2. Not Attached - useful for testing, emulate unplugging the cable. Can check whether a DHCP client obtains Ip address correctly
3. NAT - Enabled by default. Guest OS on a VM can access hosts in a physical location area network (LAN) by using a virtual NAT (network address translation) device. External networks are accessible from a guest OS. A guest machine is not accessible from a host machine, or other machines in the network with the *NAT* mode is used. Sufficient for access to the internet.
4. Ip address of the VM adapter is obtained DHCP and the Ip addresses of the network used in this netowrk mode cannot be changed in the GUI. VB has build in  DHCP server and NAT engine. A virtual NAT device usese the physical network adapter of the VB host as an external network interface. Default=10.0.2.2 Network mask=255.255.255.0
5. If two or more VMs use NAT mode each VM will obtain the 10.0.2.15 IP in its owb isolated network behind  a private virtual NAT device. Default gateway=1.0.2.2

> NAT mode for VM with VBoxManage=VBoxManage modifyvm VM_name --nic1 nat
> VM-name is the name of the virtual machine; nic1 is the number of the virtual adapter; nat is the name of the VB network mode that you need to set

6. Port forwarding can be configured VB network settings > Port Forwarding 

## NAT Network
1. Nat Network mofe for multiple machines they can communicate with each other via the network. 
2. VMs can access other hosts in the physical network and can access external network including the internet
3. Any machines from external networks as well as those from a phyical netwprk to which the host machine is connected cannot acces the VMs configured to use the NAt Network mode. 
4. Built-in VB Nat router uses a physical network interface controller of the VB host as an external interface
5. Network address and name can be changed in the global VB File>Preferences
6. Also possible to enable/disable DHCP, IPv5 and configure port forwarding
7. Default address of the NatNetwork=10.0.2.0/24
8. Default gateway IP=10.0.2.1 (x.x.x.1 template)
9. You cannot change the IP address of the gateway for the network used in the NAt network mode and change the range of IP addresses issude by the DHCP server.
> VBoxManage natnetwork add --netname natnet1 --network "192.168.22.0/24" --enable
> natnet1 is the name of the NAT network; 192.168.22.0/24 is the address of that NAT network

10. You may need to shut down to apply these settings. 

## Bridged Adaptor
1. Mode used for connecting the virtual network adapter of a VM to physical network adapter of the VB host machine connected.
2. Uses host network interface for a network connection
3. Special net filter used to filter data from the physcial network adapter of the host.
4. Used to run VMs that must be fully accessible for a physical location area network. You can access a host machine hosts of the physical network and external networks, including internet from the VM.
5. If you use the bridged mode for a wireless network adapter, you cannot use low-level features of that Wi-Fi adapter in a guest operating system.
6.  VirtualBox, the IP address of a VM virtual network adapter can belong to the same network as the IP address of the physical network adapter of the host machine when the bridged mode is used

### Prmoiscuous Mode
1. This mode allows a network adapter to pass all received traffic, no matter to which adapter the traffic is addressed.
2. There are three options of using the promiscuous mode:
    2.1 Deny. Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM. This option is set by default.
    2.2 Allow VMs. All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.
    2.3 Allow All. There are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic.
3. The Promiscuous mode can be used not only for the Bridged network mode, but also for NAT Network, Internal Network and Host-Only Adapter modes.

## Internal Network
1. VM whose adpatero are configured to work in the VB Internal Network mode are connected to an isolated virtual network. VMs connected to this network can communicate with one another but they cannot with VB host machine or with any other hosts in physical network or in external networks. 

## Host-Only Adapter
1. This network mode is used for communicating between a host and guests. A VM can communicate with other VMs connected to the host-only network, and with the host machine. The VirtualBox host machine can access all VMs connected to the host-only network.
2. Edit settings FILE > Host Network Manager

## Genreic Drivers
1. This network mode allows you to share the generic network interface. A user can select the appropriate driver to be distributed in an extension pack or be included with VirtualBox.
2. Two sub-modes are available for VirtualBox Generic Driver mode – UDP Tunnel and VDE (Virtual Distributed Ethernet) Networking.

## Port Forwarding 
1. A process of intercepting traffic addressed to the appropriate IP address and prot in addtion to redirecting that traffic to a different IP address and/or port. 
2. One of the most popular use cases for port forwarding is by providing access to particular network services that are hidden behind the NAT from external networks. After configuring port forwarding rules, clients can access the appropriate services from outside by connecting to the router’s (host’s) external IP address and specified port.
3. SSH access and HTTP access are two primary examples of pertinent use of port forwarding. 

## Conclusion
1. Powerful virtualization solution that is flexible and wide range of network settings. 
2. Each VM can use up to 8 adapters and each network adapter can emulated a the appropriate model of real Intel and AMD NICs.
3. Network adapter settings - allow you to change the MAC address of each virtual NIC, plug or unplug the cable, select the network mode.
4. 6 Network modes for different use cases including port forwarding.

[source:https://www.nakivo.com/blog/virtualbox-network-setting-guide/ ]