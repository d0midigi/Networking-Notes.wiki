# What is a Network?
A computer network can be described as a system of interconnected devices that can communicate using some common standards called the Internet Protocol Suite, or TCP/IP. These devices communicate to exchange network resources, such as files and printers, and networking services.

![image](https://github.com/user-attachments/assets/d4ea099d-0d2a-4501-a6a2-e0ce01606a1e)

The example above shows that two computers are directly connected using a cable. This small network can exchange data between just these two computers.

What if we want to expand our network? Then, we can use network devices, such as routers, switches, or hubs, to connect two or more computers together.

![image](https://github.com/user-attachments/assets/9dc3f877-4c4b-403a-866f-348e3e36eb57)

With the network topology above, all of the devices on the network can communicate with each other. That's how computer networking works.

We'll talk more about hubs and switches in just a moment. For now, remember that these devices serve as a central point for network connections to which all computers connect.

# Types of Computer Networks

Listed below are the most common types of computer networks:

* **Local Area Network (LAN)** - LANs are commonly used in small- to medium-sized companies, households, buildings, etc., with limited space.

* **Personal Area Network (PAN)** - PAN covers a short distance of 10 meters. Bluetooth is an example of a PAN.

* **Metropolitan Area Network (MAN)** - MANs are used in a single geographic region, such as a city or town.

* **Wide Area Network (WAN)** - WANs cover larger areas like different states and countries. The Internet, to date, is considered the largest WAN.

* **Wireless Local Area Network (WLAN)** - Wireless LANs are used for wireless networks, connected both wired and wireless devices.

# Local Area Network (LAN)

The term **local area network (LAN)** is commonly used to describe a network of devices in a limited area (a house, office building, etc.). This type of network is usually capable of achieving high data transfer rates (up to 10 Gbps!) at low cost. Examples of this type of network are a small office network inside a single building or your home network.

A typical SOHO (small office/home office) LAN consists of PCs, printers, switches, routers, and cabling that connects all these devices together. The following figure shows a typical LAN:

![image](https://github.com/user-attachments/assets/d225e152-3de3-4260-8cff-d6860cbacf31)

In the illustration above, we have two computers that are connected to a switch. The switch is then connected to a router that provides the LAN with access to the Internet. 

Some of the most popular LAN technologies are Ethernet, Token Ring, and FDDI. Most LAN networks use TCP/IP to communicate. Unshielded or Shielded Twisted Pair (UTP/STP) cabling is usually used in a LAN.

Ethernet is by far the most popular wired LAN technology to date. It defines wiring, signaling, connectors, frame formats, protocol rules, etc. Most modern LANs also support the wireless LAN (WLAN) technology defined by the IEEE 802.11 standards. WLANs also use radio waves instead of wires or cables for links between devices.

**Note:** The term **metropolitan area network** is used to describe a network in a single metropolitan area, hence the name. This type of network is usually bigger than a LAN yet smaller than a WAN. An example of this type of network would be a network that connects two company offices inside the same city.

# TCP/IP vs. OSI Model

There are two network models that are very much used in today's modern computing network environments. One is the OSI model and the other is the TCP/IP model. TCP/IP vs. OSI is a persistent topic in the networking field, so let's see how both models really differ.

## OSI Model

**OSI (Open Systems Interconnection)** Reference Model was created by the **International Organization for Standardization (ISO)**, an international standards-setting body. It was designed to be a reference model for describing the functions of a communications systems.

The OSI model provides a framework for creating and implementing networking standards and devices and describes how network applications on different computers can communicate through the network media.

The OSI model has seven layers, each describing a different function of data traveling through a network stack. Below is the breakdown of the OSI model's seven layers:

Layer 7 (L7) - Application
Layer 6 (L6) - Presentation
Layer 5 (L5) - Session
Layer 4 (L4) - Transport
Layer 3 (L3) - Network
Layer 2 (L2) - Data Link
Layer 1 (L1) - Physical

The layers are usually numbered from the last one, meaning that the Physical Layer (L1) is considered the first layer. It is useful to remember these layers since at some point in your networking endeavors, you will come across having to troubleshoot network issues, and using the OSI model as reference for troubleshooting will definitely come in handy. Most people learn the mnemonic "**Please Do Not Throw Sausage Pizza Away**," or "**All People Seem To Need Data Processing**."

Application ->  All
Presentation -> People
Session ->      Seem
Transport ->    To
Network ->      Need
Data Link ->    Data
Physical ->     Processing

So, what's the purpose of these layers? They are most commonly used by vendors. They enable them to implement some functionality into a networking device, enabling easier interoperability with devices from other vendors.

Here is a brief description of each of the layers of the OSI model, what they do, and what they represent.

1. **Physical Layer** - Defines how to move bits from one device to another. It details how cables, connectors, and network interface cards (NICs) are supposed to work and how to send and receive bits. The Physical Layer, Layer 1, is where one would normally start their troubleshooting processes when network connectivity issues arise, for example.

2. **Data Link Layer** - Encapsulates packets into frames. A frame contains a header and a trailer that enabled devices to communicate properly. A header (most commonly) contains a source and a destination MAC address. A trailer contains the Frame Check Sequence (FCS) filed, which detects transmission errors. The data link has two sublayers, known as:
  * Logical Link Control (LLC) Sublayer - Used for flow control and error detection.
  * Media Access Control (MAC) Sublayer - Used for hardware addressing and controlling the access method.

3. **Network Layer** - Defines device addressing, routing, and path determination. Device (logical) addressing is used to identify a host on a network (e.g., by its IP address).

4. **Transport Layer** - Segments big chunks of data received from the upper layer protocols. Establishes and terminates connections between two computers. Used for flow control and data recovery.

5. **Session Layer** - Defines establishing and terminating a sessions between two communicating systems.

6. **Presentation Layer** - Defines data formats. Compression and encryption are defined at this layer.

7. **Application Layer** - This layer is the closes to the user. It enables network applications to communicate with other network applications (e.g., instant messaging, streaming audio or video, printing jobs, etc.).

Below shows which protocols reside on which layer of the OSI model. (**Note**: This is not an exhaustive list as many more protocols reside at each layer. This is to give you an idea of the majority of these protocols fall into which layers of the OSI model). 

* Application ->    HTTP
* Presentation ->   MIME
* Session ->        SSL, NetBIOS
* Transport ->      TCP, UDP
* Network ->        IP, ICMP
* Data Link -       PPP, HDLC
* Physical ->       Ethernet

## The TCP/IP Model

The TCP/IP model was created in the 1970s by the **Defense Advanced Research Project Agency (DARPA)** as an open, vendor-neutral, public networking model. Like the OSI model, it describes general guidelines for designing and implementing computer protocols. It consists of four layers: Network Access, Internet, Transport, and Application.

* Application
* Transport
* Internet
* Network Access

The following below shows the comparison between the TCP/IP vs. OSI model:

**TCP/IP Model               OSI Model**
Application                Application, Presentation, Session
Transport                  Transport
Internet                   Network
Network Access             Data Link, Physical

As you can see from the layout above, the TCP/IP model has fewer layers than the OSI model. The OSI model's Application, Presentation, and Session layers are merged into a single layer in the TCP/IP model. Also, the Physical and Data Link layers are called the Network Access layer in the TCP/IP model. Here is a brief description of each layer:

1. **Network Access Layer** - Defines the protocols and hardware required to deliver data across a physical network.

2. **Internet Layer** - Defines the protocols for logically transmitting packets over the network.

3. **Transport Layer** - Defines protocols for setting up the level of transmission services for applications. This layer is responsible for the reliable transmission of data and the error-free delivery of packets.

4. **Application Layer** - Defines protocols for node-to-node application communications and provides services to the application software running on a computing device.

**Differences Between TCP/IP vs. OSI Model**

There are other differences between these two models besides the obvious differences in the number of layers. OSI model prescribes the steps needed to transfer data over a network, and it is very specific in it, defining which protocol is used at each layer and how. The TCP/IP model is not that specific. It can be said that the OSI model prescribes and TCP/IP model describes.

TCP/IP Suite of Protocols

The TCP/IP suite is a set of protocols used on computer networks today (most notably on the Internet). It provides an end-to-end connectivity by specifying how data should be packetized, addressed, transmitted, routed, and received on a TCP/IP network. This functionality is organized into four abstraction layers and each protocol in the suite resides in a particular layer.

The TCP/IP suite is named after its most important protocols, the Transmission Control Protocol (TCP) and the Internet Protocol (IP). Some of the protocols included in the TCP/IP suite are:

* **ARP (Address Resolution Protocol)** - Used to associate an IP address with a MAC address.

* **IP (Internet Protocol)** - Used to deliver packets from the source host to the destination host based on the IP addresses.

* **ICMP (Internet Control Message Protocol)** - Used to detect and report network error conditions. Most commonly referred to and used as 'ping.'

* **TCP (Transmission Control Protocol)** - A connection-oriented protocol that enables the reliable data transfer between two communicating devices.

* **UDP (User Datagram Protocol)** - A connectionless protocol for data transfer. Since a session is not created before the data transfer, there is no guarantee of data delivery.

* **FTP (File Transfer Protocol)** - Used for file transfers from one internal or external host to another.

* **Telnet (Telecommunications Network)** - Used to connect and issue commands on a remote computers.

* **DNS (Domain Name System)** - Used for host names to the IP address resolution.

* **HTTP (Hypertext Transfer Protocol)** - Used to transfer files (text, graphic images, sound, video, and other multimedia files) on the World Wide Web (WWW).

The following layout below shows which protocols reside on which layer of the TCP/IP model. (**Note**: This is not an exhaustive list).

**Layer                   Protocol**
Application             HTTP, NFS, DNS, telnet, FTP, SNMP
Transport               TCP, UDP
Internet                IPv4, IPv6, ARP, ICMP
Link                    Ethernet (IEEE 802.3), Token Ring, FDDI