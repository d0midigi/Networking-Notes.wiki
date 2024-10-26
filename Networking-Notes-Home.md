# Understanding Computer Networks

A computer network connects multiple devices using a common protocol suite, known as the Internet Protocol Suite or TCP/IP. This system allows devices to communicate and share resources, such as files, printers, and networking services.

![image](https://github.com/user-attachments/assets/d4ea099d-0d2a-4501-a6a2-e0ce01606a1e)

In the example above, two computers are directly connected via a cable, forming a simple network limited to these two devices.

If we want to expand our network, we can use devices like routers, switches, or hubs to connect multiple computers.

![image](https://github.com/user-attachments/assets/9dc3f877-4c4b-403a-866f-348e3e36eb57)

With this setup, all devices on the network can communicate with each other, demonstrating the fundamentals of computer networking.

We'll explore hubs and switches in more detail shortly. For now, know that these devices act as central points that enable network connections between devices.

## Types of Computer Networks

The most common types of computer networks include:

* **Local Area Network (LAN)** - Used within small- to medium-sized spaces like homes or offices.
* **Personal Area Network (PAN)** - Covers short distances, typically around 10 meters. Bluetooth is a common PAN technology.
* **Metropolitan Area Network (MAN)** - Spans a city or town.
* **Wide Area Network (WAN)** - Covers large areas, such as different states or countries, with the Internet being the largest WAN.
* **Wireless Local Area Network (WLAN)** - A wireless LAN connects both wired and wireless devices.

## Local Area Network (LAN)

A **Local Area Network (LAN)** covers a limited area, such as a home or office, often achieving high data transfer rates at a low cost. Common LAN setups include PCs, printers, switches, routers, and cabling to connect all devices.

![image](https://github.com/user-attachments/assets/d225e152-3de3-4260-8cff-d6860cbacf31)

The example above shows two computers connected to a switch, which links to a router that provides Internet access. Popular LAN technologies include Ethernet, Token Ring, and FDDI. Modern LANs frequently use the TCP/IP protocol and typically employ UTP/STP cabling.

Ethernet is the most common wired LAN technology, defining wiring, signaling, connectors, and protocol rules. Wireless LAN (WLAN) technology, based on IEEE 802.11 standards, allows wireless connections between devices.

**Note:** A **Metropolitan Area Network (MAN)** connects devices within a single metropolitan area, bridging the gap between a LAN and a WAN. An example would be a network connecting company offices within the same city.

## TCP/IP vs. OSI Model

The OSI and TCP/IP models are widely used to describe networking structures. Each model provides guidelines for building and troubleshooting networks, though they differ in scope and implementation.

### OSI Model

The **OSI (Open Systems Interconnection) Model**, developed by the **International Organization for Standardization (ISO)**, defines functions of a communications system across seven layers:

1. **Physical Layer** - Manages transmission of raw bits over a physical medium.
2. **Data Link Layer** - Encapsulates data into frames, handling MAC addresses and error checking.
3. **Network Layer** - Handles device addressing, routing, and path determination.
4. **Transport Layer** - Manages data segmentation, flow control, and error recovery.
5. **Session Layer** - Establishes and terminates sessions between systems.
6. **Presentation Layer** - Manages data formatting, encryption, and compression.
7. **Application Layer** - Closest to the user, enabling applications to communicate over the network.

**Mnemonic**: *Please Do Not Throw Sausage Pizza Away* (Physical, Data Link, Network, Transport, Session, Presentation, Application).

Protocols align with OSI layers as follows:

| **OSI Layer**   | **Example Protocol**     |
|-----------------|--------------------------|
| Application     | HTTP                     |
| Presentation    | MIME                     |
| Session         | SSL, NetBIOS             |
| Transport       | TCP, UDP                 |
| Network         | IP, ICMP                 |
| Data Link       | PPP, HDLC                |
| Physical        | Ethernet                 |

### TCP/IP Model

Created by **DARPA**, the TCP/IP model provides a four-layer framework:

1. **Network Access Layer** - Governs protocols and hardware for physical data delivery.
2. **Internet Layer** - Manages packet routing and addressing.
3. **Transport Layer** - Ensures reliable data transmission and error-free delivery.
4. **Application Layer** - Provides communication protocols for application interactions.

| **TCP/IP Layer**    | **OSI Layers Equivalent**               |
|---------------------|-----------------------------------------|
| Application         | Application, Presentation, Session      |
| Transport           | Transport                               |
| Internet            | Network                                 |
| Network Access      | Data Link, Physical                     |

The TCP/IP suite includes several key protocols:

* **ARP** - Matches IP addresses to MAC addresses.
* **IP** - Routes packets between devices.
* **ICMP** - Detects and reports network issues (e.g., via 'ping').
* **TCP** - Ensures reliable data transfer between devices.
* **UDP** - Allows connectionless data transfer without delivery guarantees.

Encapsulation is the process of wrapping data in a header and sometimes a trailer, creating distinct data units at each layer.

In the OSI and TCP/IP models, this process can be represented as:

| **Layer**       | **Data Unit** |
|-----------------|---------------|
| Network Access  | Frame         |
| Internet        | Packet        |
| Transport       | Segment       |

For example, when sending an email, each layer adds its own information until the message is transmitted over the physical network.