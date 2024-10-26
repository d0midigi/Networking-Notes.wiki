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

### Encapsulation in OSI and TCP/IP Models

Encapsulation is the process of adding headers (and sometimes trailers) around data as it moves through the layers of a network model. This process is illustrated well by the TCP/IP four-layer model:

1. **Application Layer**: When you send an email from an application like Outlook or Thunderbird, the data starts at the Application layer.
2. **Transport Layer**: The Transport layer receives this data, encapsulates it with a header containing information such as port numbers, then passes it to the Internet layer.
3. **Internet Layer**: The Internet layer further encapsulates the data with its own header, typically including source and destination IP addresses, before passing it to the Network Access layer.
4. **Network Access Layer**: This layer adds both a header and a trailer, then sends the data over the physical network link.

In short, each layer adds its own information, enabling reliable communication across the network. Below is an overview of the specific terms for the encapsulated data at each layer:

- **Frame** – Used at the Network Access layer, includes both header and trailer.
- **Packet** – Used at the Internet layer, contains IP addresses in the header.
- **Segment** – Used at the Transport layer, includes port numbers and sequence/acknowledgment details.

> **Note:** *Decapsulation* is the reverse process, where headers and trailers are removed as data moves up through the layers on the receiving device.

### Data Encapsulation in the OSI Model

In the OSI model, each layer similarly requests services from the layer directly below it, with the lower layer encapsulating the upper layer’s data. The OSI model refers to encapsulated data at each layer as a **Protocol Data Unit (PDU)**, a structured data packet that includes headers, trailers, and the encapsulated information. OSI layers are numbered 1 to 7, with Layer 1 being the Physical layer. For instance, a "Layer 3 PDU" represents data at the Network layer. 

Encapsulation makes communication between network devices possible by allowing each layer to add and interpret its own information, providing both structure and reliability in data transfer across complex networks.

![image](https://github.com/user-attachments/assets/54685c45-f47b-465a-b60f-c4aae76d041d)

# Cisco IOS Operating Systems Overview

Cisco's Internetwork Operating System (IOS) is a multitasking OS widely used on Cisco routers and switches. It operates through a command-line interface (CLI) with a set of multiple-word commands that allow users to configure routing, switching, internetworking, and other device features.

Note: Older Cisco switches ran CatOS, a legacy CLI-based operating system.

When a Cisco device is first started, such as a Cisco 3745 router, IOS displays system details like processor type, memory, interfaces, and more.

Example:

vbnet
Copy code
Cisco 3745 (R7000) processor (revision 2.0) with 249856K/12288K bytes of memory.
Processor board ID FTX0945W0MY
R7000 CPU at 350MHz, Implementation 39, Rev 2.1, 256KB L2, 512KB L3 Cache
5 FastEthernet interfaces
DRAM configuration is 64 bits wide with parity enabled.
151K bytes of NVRAM.

Press RETURN to get started!
Accessing Cisco IOS
Cisco IOS can be accessed in several ways:

Console Access: Typically used for initial device setup. Most Cisco devices have a console port and can be connected to a computer via a rollover cable. The cable requires an adapter to connect from a serial interface on the computer to an RJ-45 port on the Cisco device.

Note: Newer devices often include a USB console port due to the decline of serial ports on modern PCs.

Telnet Access: A network-access method used to configure IOS remotely, provided the device has an IP address and Telnet server enabled. Telnet uses TCP port 23 but is generally avoided due to its lack of encryption, which sends passwords and data as clear text. SSH is typically preferred.

SSH Access: Similar to Telnet but with added security. SSH encrypts communication using public-key cryptography, allowing secure remote access. SSH uses TCP port 22.

IOS Modes
Cisco IOS has three primary command modes and several sub-modes, each designed for different levels of configuration and management:

User EXEC Mode: The default mode upon accessing IOS, allowing only basic commands, such as ping and telnet.
Privileged EXEC Mode: Accessed by entering the enable command from User EXEC Mode. This mode provides greater access and can be password-protected, allowing for device configuration changes.
Global Configuration Mode: Accessed by typing configure terminal from Privileged EXEC Mode. This mode allows comprehensive configuration changes across the device.
In Global Configuration Mode, users can enter various sub-modes. For instance, to configure an interface, users enter the Interface Configuration sub-mode by typing interface INTERFACE_TYPE INTERFACE_NUMBER (e.g., interface FastEthernet 0/1). Here, commands specific to that interface can be applied.

# Ports on an IOS Device

Cisco refers to the term **interface** to describe physical ports on its IOS devices, which can be configured with various settings depending on whether they are on a router or a switch. Taking the Cisco 1841 router as an example:

![image](https://github.com/user-attachments/assets/75190224-fd81-4fe0-b5a8-c8ad4e25eeb6)

### Cisco 1841 Rear View
1. **Slot 1**: Expansion slot for network cards. This allows the installation of additional interface cards.
2. **Kensington Security Slot**: Used to physically secure the router, helping to prevent theft.
3. **Fast Ethernet Port 0/1**: Fast Ethernet port with an LED status indicator.
4. **Console Port**: Connects directly to the router’s command-line interface (CLI) for management via a laptop and console cable.
5. **Slot 0**: Another expansion slot for network interface cards, numbered from right to left.
6. **CompactFlash Memory Slot**: Holds the IOS operating system image.
7. **USB Port**: Allows file transfers to and from the router using a USB drive.
8. **Fast Ethernet Port 0/0**: Additional Fast Ethernet port with an LED status indicator.
9. **Aux Port**: Supports a legacy modem for out-of-band management, though it’s rarely used today.
10. **On/Off Switch**: Power control for the device.
11. **Power Input Socket**: Connects the router to a power source.

To view basic interface information, use the `show ip interface brief` command in privileged exec mode. This command provides an overview of the router’s interfaces:

```
Router#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        192.168.0.1     YES manual administratively down down 
FastEthernet0/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

### Breakdown of Output Columns:
- **Interface**: Shows the type and identifier, such as `FastEthernet0/0`. The first number refers to the slot, and the second refers to the port.
- **IP-Address**: Lists the IP address assigned to the interface.
- **OK?**: Indicates IP address validity; "YES" signifies it’s valid.
- **Method**: Shows how the IP is assigned; "manual" indicates manual configuration, while "DHCP" signifies automatic assignment.
- **Status**: "Up" means the interface is administratively active.
- **Protocol**: "Up" means the interface protocol is operational.

To configure a specific interface, enter the `interface TYPE SLOT/PORT` command in global config mode to access interface submode. Here, you can set interface-specific options, such as speed:

```
Router(config)#interface f0/0
Router(config-if)#speed 100
```

On Cisco switches, ports are active by default once powered on. On routers, however, you must manually enable interfaces with the `no shutdown` command:

```
Router(config)#int f0/0
Router(config-if)#no shutdown

%LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up
```

To confirm IP addresses and interface status, use `show ip interface brief` again:

```
Router#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        192.168.0.1     YES manual up                    up 
FastEthernet0/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
``` 

This command gives a quick summary of the operational status and configuration of each interface.

# Auxiliary Ports on a Cisco Router

Most Cisco routers come with an **Auxiliary (Aux) port**, which serves as a backup asynchronous port. Typically used as a dial-up port, the Aux port allows for remote router management. When connected to a modem, it enables an administrator to dial in and access the router’s command-line interface (CLI).

### Connecting a Modem to the Aux Port
To establish remote access via the Aux port, the network administrator uses a terminal emulation program to connect to the router. Configuring the Aux port is similar to setting up the console port:

```shell
Router(config)#line aux 0
Router(config-line)#password cisco
Router(config-line)#login
```

In this example, the **password** command sets a password for users dialing in, and the **login** command enforces password checking. This setup provides secure remote access to the router through the Aux port.