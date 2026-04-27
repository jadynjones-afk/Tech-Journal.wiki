<img width="339" height="552" alt="image" src="https://github.com/user-attachments/assets/1adf34f6-e810-422a-8e4b-41ee5c49b5b6" />


OSI Model
7. Application | Support for applications | HTTP, FTP, SMTP (email)
6. Presentation | Protocol conversion, data translation | ASCII, JPEG
5. Session | Establishes, manages, and terminates sessions | NFS, SQL
4. Transport | Ensures error-free packets | TCP, UDP
3. Network | Provides routing decisions | IP, IPX
2. Data link | Provides for the flow of data | MAC addresses
1. Physical | Signals and media | NICs, twisted-pair cable, fiber


Briefly, the OSI model consists of the following layers:

1. [Physical layer](https://learning-oreilly-com.cobalt.champlain.edu/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_418): Provides the electrical and mechanical connection to the network. Examples of technologies working in this layer are Electronic Industries Alliance/Telecommunications Industry Association (EIA/TIA)–related technologies, UTP, fiber, and network interface cards (NICs).

Physical Layer

Layer 1 of the OSI model, which provides the electrical and mechanical connection to the network

2. [Data link layer](https://learning-oreilly-com.cobalt.champlain.edu/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_119): Handles error recovery, flow control (synchronization), and sequencing (which terminals are sending and which are receiving). It is considered the “media access control layer” and is where media access control (MAC) addressing is defined. The Ethernet 802.3 standard is defined in this area, which is why the MAC address is sometimes called the Ethernet address.

Data Link Layer

Layer 2 of the OSI model, which handles error recovery, flow control (synchronization), and sequencing

3. [Network layer](https://learning-oreilly-com.cobalt.champlain.edu/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_370): Accepts outgoing messages and combines messages or segments into packets, adding a header that includes routing information. It acts as the network controller. Examples of protocols working in this layer are Internet Protocol (IP) and Internetwork Packet Exchange (IPX).

Network Layer

Layer 3 of the OSI model, which accepts outgoing messages and combines messages or segments into packets, adding a header that includes routing information

4. [Transport layer](https://learning-oreilly-com.cobalt.champlain.edu/library/view/networking-essentials-a/9780134866116/glossary.xhtml#glo_585): Is concerned with message integrity between source and destination. It also segments/reassembles (the packets) and handles flow control. Examples of protocols working in this layer are Transmission Control Protocol (TCP) and User Datagram Protocol (UDP).

Transport Layer

Layer 4 of the OSI model, which is concerned with message integrity between source and destination

5. [Session layer] Provides the control functions necessary to establish, manage, and terminate the connections as required to satisfy the user request. Examples of technologies working in this layer are Network File System (NFS) and Structured Query Language (SQL).

Session Layer

Layer 5 of the OSI model, which provides the control functions necessary to establish, manage, and terminate the connections

6.  Accepts and structures the messages for the application. It translates the message from one code to another, if necessary. This layer is responsible for data compression and encryption. Examples of technologies working in this layer are American Standard Code for Information Interchange (ASCII) and Joint Photographic Experts Group (JPEG).

Presentation Layer
 Layer 6 of the OSI model, which accepts and structures the messages for the application

7. [Application layer] Interacts with application programs that incorporate a communication component such as your Internet browser and email. This layer is responsible for logging the message in, interpreting the request, and determining what information is needed to support the request. Examples are Hypertext Transfer Protocol (HTTP) for web browsing, File Transfer Protocol (FTP) for transferring files, and Simple Mail Transfer Protocol (SMTP) for email transmission.

Application Layer

Layer 7 of the OSI model, which interacts with application programs that incorporate a communication component such as your Internet browser and email


MAC Addresses:
The MAC address is a 12 digit hexadecimal number that is most often displayed with a colon or hypen separating every two digits (an octet), making it easier to read.

Example: A MAC address of 2c549188c9e3 is typically displayed as 2C:54:91:88:C9:E3 or 2c-54-91-88-c9-e3.


Understand MAC Address Structure: A MAC address consists of 12 hexadecimal digits, typically displayed in six pairs (e.g., 00:1A:2B:3C:4D:5E).

Identify the OUI: The first three pairs (first 24 bits) represent the Organizationally Unique Identifier (OUI), which identifies the manufacturer.

Use Online OUI Lookup Tools: Visit websites like IEEE's OUI database or MAC vendors lookup tools to find the manufacturer associated with the OUI.

Extract the UID: The last three pairs of the MAC address represent the Unique Identifier (UID) for the specific device.

Check Manufacturer Documentation: Refer to the device's documentation or packaging for information on the MAC address and its components.

Use Command Line Tools: On Windows, use getmac or on Linux, use ip link to view MAC addresses and their details.

Network Scanning Tools: Utilize network scanning software (e.g., Nmap) to identify devices on your network and their associated MAC addresses.

Consult Manufacturer Support: If needed, contact the manufacturer's support for assistance in identifying the MAC address details.
https://maclookup.app/


IV. IPv4 Address Classes and Subnetting

When IPv4 was originally created, it defined 5 Subnet Classes; A through E, with each class having specific characteristics based on the first few bits of the address. These primary classes are:

Class A: For large networks, with addresses from 0.0.0.0 to 127.255.255.255. Subnet mask 255.0.0.0 (/8)

Class B: For medium-sized networks, with addresses from 128.0.0.0 to 191.255.255.255. Subnet mask 255.255.0.0 (/16)

Class C: For small networks, with addresses from 192.0.0.0 to 223.255.255.255. Subnet mask 255.255.255.0 (/24)

Class D: Used for multicast addresses (not for general network assignments) with addresses from 224.0.0.0 to 239.255.255.255.

Class E: Reserved for experimental purposes with addresses from 240.0.0.0 to 255.255.255.255.

Classes A through C were, and still are, the only subnets that are allocated for public use.

A Class A subnet has 16,777,216 IP addresses, a Class B has 65,536 addresses, and a Class C has 256 addresses.

How to define a IP Adress host
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/591ffaf3-2149-4e3f-ae31-e03cfb0195af" />


<img width="460" height="336" alt="image" src="https://github.com/user-attachments/assets/612fa083-4603-458b-964c-08867ed4fdab" />


A Wildcard Mask is a 32-bit pattern applied to an [IP address](https://www.geeksforgeeks.org/computer-science-fundamentals/what-is-an-ip-address/) to determine which part of the address is relevant and which part can be ignored. It is similar to a subnet mask but works differently. The wildcard mask has 1s where bits should be ignored and 0s where bits must match exactly.

For example:

IP Address: 192.168.1.10
Wildcard Mask: 0.0.0.255
Here, the mask indicates that the first three octets (192.168.1) should match exactly, but the last octet (10) can vary, making the address range 192.168.1.0 to 192.168.1.255.


<img width="916" height="679" alt="image" src="https://github.com/user-attachments/assets/2b29c1cf-83b8-45de-94f5-541df9bd5747" />

 

<img width="957" height="615" alt="image" src="https://github.com/user-attachments/assets/c65b77dd-9325-461d-b321-3b401831155d" />


Token Ring Topology

A network topology configured in a logical ring that complements the token passing protocol

<img width="823" height="693" alt="image" src="https://github.com/user-attachments/assets/beb27e9e-ca65-497d-8414-3494aac402e4" />


Bus Topology

A system in which the computers share the media (coaxial cable) for data transmission

<img width="931" height="438" alt="image" src="https://github.com/user-attachments/assets/6676e772-6884-4831-ac72-0966d9de8cde" />


Star Topology

The most common networking topology in today’s LANs, where all networking devices connect to a central switch or hub
<img width="931" height="949" alt="image" src="https://github.com/user-attachments/assets/562a81a2-240c-490b-ace5-f47675dfc887" />

Mesh Topology

A topology in which all networking devices are directly connected to each other
<img width="925" height="509" alt="image" src="https://github.com/user-attachments/assets/6a459773-9297-4a6a-880b-62be1900773d" />



Routing Table:

A table that keeps track of the routes to use for forwarding data to its destination

MAC Address:

A unique 6-byte address assigned by the vendor of a network interface card

Gateway Address
The term [gateway] is used to describe the address of the networking device that enables the hosts in a LAN to connect to networks and hosts outside the LAN. For example, for all hosts in LAN A, the gateway address is 10.10.10.250. This address is configured on the host computer. Any IP packets with a destination outside the LAN are sent to the gateway address. The gateway address is referred to as default gateway on Windows OS and as the router on Mac OS.

Routers use the information about the network segments to determine where to forward data packets. For example, the network segments that connect to RouterA include the following:

10.10.20.0

10.10.200.0

10.10.100.0

Static Route

A data traffic route that has been manually entered into either a router’s or a computer’s routing table
RouterA(config)#ip route 10.10.10.0 255.255.255.0 10.10.200.2
10.10.10.0 to 255.255.255.0 to 10.10.200.2


Destination Subnet IP Address | Subnet Mask | Next Hop IP Address
-- | -- | --
10.10.20.0 | 255.255.255.0 | 10.10.200.1

Dynamic Routing Protocols

Protocols that dynamically update a routing table to account for loss or changes in routes or changes in data traffic
Dynamic routing protocols are responsible for four primary features:

* What information is exchanged between routers

* When updated routing information is exchanged

* Steps for reacting to changes in the network

* Criteria for establishing the best route selection

VLAN (Virtual LAN)

A group of host computers and servers that are configured as if they are in the same LAN even if they reside across routers in separate LANs

Service Set Identifier (SSID)

A name that is used to identify your wireless network and is used by your access point or wireless router to establish an association

Access point: An access point is used to interconnect wireless devices and provide a connection to the wired LAN. The data transfer speeds for access points are dictated by the choice of wireless technology for the clients, but these devices can support up to Wireless-ac. [Figure 1-15]

Full Channel

All the link elements from the wall plate to the hub or switch

WPA

Wi-Fi Protected Access

WPA2 is an improved version of WPA. It uses [AES] (Advance Encryption Standard) as its encryption algorithm and [CCMP] (Counter Mode with Cipher Block Chaining Message Authentication Code Protocol) as its key management.

DHCP

Dynamic Host Configuration Protocol

ipconfig /all

A command that enables the MAC address information to be displayed from the command prompt

ping

Command used to test that a device on the network is reachable

Running a tracert (traceroute) from the VPN server (192.168.20.2) to the client on the VPN network (192.168.20.31) shows a single hop. The VPN remote client appears to be on the same home network.

The following example demonstrates the use of the nslookup command to look up the NS records of the domain example. com 

ICMP

Internet Control Message Protocol, which verifies that messages are being delivered

ARP

Address Resolution Protocol

DHCP

Dynamic Host Configuration Protocol

Examples are Hypertext Transfer Protocol (HTTP)

HTTP functions at which layer of the OSI model is layer 7

The steps needed to configure RIPv2 are almost exactly the same as for configuring RIPv1. The only difference is that the version must be specified in the router rip configuration. The following example shows how to start with the RIP configuration from earlier in this chapter and enter the router’s configuration mode (Router(config)#) and input the command router rip to use the RIP routing protocol. The next step is to configure RIPv2 to be used with the command version 2. (If you don’t specify the version, RIPv1 is used by default.) This is what these two steps look like:

OSPF

Open Shortest Path First

Interior Gateway Protocol (IGP) working group for the Internet Engineering Task Force ([IETF] specifically for use in TCP/IP networks.

EGP (Exterior Gateway Protocol) and IGP (Interior Gateway Protocol) are both routing protocols used in computer networks, but they differ in their scope and purpose. EGP is an older protocol primarily used for exchanging routing information between different autonomous systems (AS) in the internet. It is designed to handle inter-domain routing and is considered an exterior gateway protocol. On the other hand, IGP is used within an autonomous system to exchange routing information between routers. It focuses on intra-domain routing and is considered an interior gateway protocol. While EGP is used for routing between different ASs, IGP is used for routing within a single AS, making them suitable for different network environments.

Firewall Protection

A type of protection used to prevent unauthorized access to your network

