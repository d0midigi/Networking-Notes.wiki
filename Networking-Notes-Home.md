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

![image](https://github.com/user-attachments/assets/c8f16b39-bebe-4221-9c4c-3f6051934eed)


### Connecting a Modem to the Aux Port
To establish remote access via the Aux port, the network administrator uses a terminal emulation program to connect to the router. Configuring the Aux port is similar to setting up the console port:

```shell
Router(config)#line aux 0
Router(config-line)#password cisco
Router(config-line)#login
```

In this example, the **password** command sets a password for users dialing in, and the **login** command enforces password checking. This setup provides secure remote access to the router through the Aux port.

## Cisco Console Rollover Cable

A **rollover cable** typically comes with Cisco devices and is essential for initial configuration. This cable connects a computer’s serial port to the device’s console port. Named "rollover" because its wiring flips from end to end, the wire at pin 1 connects to pin 8 on the opposite end, pin 2 to pin 7, and so on.

The rollover cable is distinctively **light blue** and features a **DB-9 connector** at one end and an **RJ-45 connector** at the other:

![image](https://github.com/user-attachments/assets/f910a1bc-929e-44c0-9061-72553a7c7578)


### Using the Rollover Cable
To configure a Cisco device, connect the DB-9 end to your computer’s serial port and the RJ-45 end to the device's console port (typically marked in blue). Once connected, use terminal emulation software like **PuTTY** or **HyperTerminal** to access the device. Be sure to match the console port settings in your terminal software to the default Cisco configuration:

- **Baud Rate**: 9600
- **Hardware Flow Control**: None
- **Data Bits**: 8
- **Parity**: None
- **Stop Bits**: 1

![image](https://github.com/user-attachments/assets/3ba6c387-107b-4f7c-a968-485dccbed4ab)

> **Note:** Newer Cisco devices often feature a USB console port, accommodating modern PCs that may lack serial ports.

# Finding Help in IOS

You can use the question mark (`?`) in Cisco IOS to display available commands within the current mode. For example:

```
Router#?
Exec commands:
  <1-99>      Session number to resume
  auto        Exec level Automation
  clear       Reset functions
  clock       Manage the system clock
  configure   Enter configuration mode
  connect     Open a terminal connection
  ...
```

If the output spans multiple pages, pressing the **spacebar** will show the next page, while **Enter** advances line-by-line. Press **q** to quit.

To filter commands by starting letters, type the letters followed by `?`:

```
Router#de?
debug  delete
```

For multi-word commands, you can use `?` after each keyword for the next option:

```
Router#debug ?
  aaa           AAA Authentication, Authorization and Accounting
  eigrp         EIGRP Protocol information
  ...
Router#debug eigrp ?
  fsm      EIGRP Dual Finite State Machine events/actions
  packets  EIGRP packets
```

Cisco IOS also supports **autocomplete**. Typing the initial characters and pressing **Tab** completes the command if there's only one match. Partial command abbreviations are also accepted, such as `sh ip int b` instead of `show ip interface brief`:

```
Router#sh ip int b
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES NVRAM  administratively down down 
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down 
...
```

However, if an abbreviation is **ambiguous**, IOS will return an error:

```
Router#sh ip in b
% Ambiguous command: "sh ip in b"
```

The message indicates that `in` could refer to multiple commands, like `inspect` or `interface`.

# IOS Command Modes

Cisco IOS has three main command modes: **User EXEC**, **Privileged EXEC**, and **Global Configuration**. Each mode serves a unique purpose and has its own commands, with additional submodes available in the Global Configuration mode for specific configurations.

### 1. User EXEC Mode
This is the initial mode upon logging into a Cisco device and has limited commands, mostly for viewing statistics and basic troubleshooting. The prompt is displayed as `Router>`.

**Example commands:**
- `ping` - Sends echo messages
- `show` - Displays system information
- `traceroute` - Traces route to a destination

Abbreviations are supported; for example, typing `pin` for `ping` works because no other command starts with these letters.

### 2. Privileged EXEC Mode
This mode, also called **Enable Mode**, allows access to more commands than User EXEC. It requires entering the `enable` command from User EXEC mode. Commands include saving configurations, reloading the device, and accessing configuration mode. The prompt is displayed as `Router#`.

**Example commands:**
- `copy` - Copies files
- `debug` - Enables debugging functions
- `configure` - Enters configuration mode
- `write` - Saves the running configuration

### 3. Global Configuration Mode
In this mode, you configure the device. Access it by typing `configure terminal` or `conf t` from Privileged EXEC mode. The prompt displays as `Router(config)#`. Commands here set device-wide configurations such as hostname and authentication, and allow access to configuration **submodes** like interface configuration.

**Example commands:**
- `hostname` - Sets device hostname
- `interface` - Configures specific interfaces
- `ip` - Configures IP settings

### Submode Commands
Global Configuration Mode includes various **submodes** for specific resources:
- **Interface Configuration Mode**: Enter by specifying the interface with `interface TYPE/NUMBER`. The prompt changes to `Router(config-if)#`. 
  - `description` - Adds an interface description
  - `shutdown` - Disables the interface
  - `ip address` - Sets IP for the interface

### Command Navigation Tips
- `?` - Lists available commands in the current mode or displays command completions.
- Abbreviations - Supported in all modes. For instance, `sh ip int b` works instead of `show ip interface brief`.
- **Autocomplete** - Start typing a command and press **Tab** to complete it if there’s only one match.
  
### Mode Summary:
| Mode               | Prompt         | Accessed By           | Purpose                                              |
|--------------------|----------------|-----------------------|------------------------------------------------------|
| User EXEC          | `Router>`      | Login                 | Basic command access and troubleshooting             |
| Privileged EXEC    | `Router#`      | `enable`             | Enhanced access, device maintenance, configuration   |
| Global Configuration | `Router(config)#` | `configure terminal` | Device configuration                                |
| Interface Configuration | `Router(config-if)#` | `interface TYPE/NUMBER` | Interface-specific settings                       |

Each command mode and submode provides specific commands and prompts to help manage and configure Cisco devices effectively.

# Running Privileged Commands in Global Config Mode

Starting with IOS version 12.3, Cisco introduced the **do** command, allowing users to run **privileged EXEC** commands from within **global configuration mode** and **submodes** without needing to exit the current mode. This feature is particularly useful for checking interface status or device configurations directly while making changes, saving time and reducing the need to navigate between modes.

### Example:
If you’re in **interface configuration mode** and need to view interface details, you can use the **do** keyword before your command. Without **do**, the command won’t be recognized.

```plaintext
Router(config)#interface g0/0
Router(config-if)#show interface g0/0
                    ^
% Invalid input detected at '^' marker.
```

To make it work, add **do** before the command:

```plaintext
Router(config-if)#do show interface g0/0
GigabitEthernet0/0 is administratively down, line protocol is down (disabled)
  Hardware is CN Gigabit Ethernet, address is 0030.a3ab.1601 (bia 0030.a3ab.1601)
  MTU 1500 bytes, BW 1000000 Kbit, DLY 10 usec,
  reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s, media type is RJ45
  ...
```

With **do**, the command successfully executes, allowing you to view interface details without leaving **interface configuration mode**. This feature helps streamline configuration and troubleshooting by keeping you within the configuration context while accessing essential information.

# PIPE Character in IOS

The **pipe character (|)** in IOS is a powerful feature that enhances command output by allowing users to filter results based on specific criteria. By sending the output of a command through various functions, you can focus on the most relevant information without sifting through excessive data. Here are some key functions you can use with the pipe command:

### Examples of Using the Pipe Function

1. **Begin Function**
   - **Command:** `show running-config | begin interface`
   - **Description:** Displays the running configuration starting from the first occurrence of the word "interface."
   - **Output:**
     ```plaintext
     interface FastEthernet0/0
      ip address 10.10.10.1 255.255.255.0
      duplex auto
      speed auto
     !
     interface FastEthernet0/1
      no ip address
      shutdown
      duplex auto
      speed auto
     ```
   - **Abbreviation:** This can also be abbreviated to `show run | b int`.

2. **Include Function**
   - **Command:** `show run | include password`
   - **Description:** Displays only lines containing the word "password."
   - **Output:**
     ```plaintext
     no service password-encryption
     enable password cisco
     password cisco
     password cisco
     ```
   - **Note:** The include function shows exact matches without context, which can sometimes lead to confusion.

3. **Section Function**
   - **Command:** `show run | section vty`
   - **Description:** Displays only the section of the running configuration related to virtual terminal lines (VTY).
   - **Output:**
     ```plaintext
     line vty 0 4
      password cisco
      login
     line vty 5 15
      password cisco
      login
     ```
   - **Usefulness:** This function helps you to view the configuration for specific features, such as routing protocols, as shown below:

   - **Command:** `show run | sec ospf`
   - **Output:**
     ```plaintext
     ip ospf cost 100
     router ospf 1
      log-adjacency-changes
      passive-interface FastEthernet0/0
      network 10.10.0.0 0.0.255.255 area 0
     ```

### Note:
- **Cisco Packet Tracer** does not support the pipe function, so these commands and examples are best practiced in environments like **GNS3** or physical Cisco devices.

Using the pipe command can significantly streamline the troubleshooting and configuration review process, making it easier to find the specific details you need quickly.

# Running and Startup Configuration

### Running and Startup Configuration in Cisco Devices

In Cisco devices, there are two primary configuration files that manage how the device operates:

1. **Running Configuration**
2. **Startup Configuration**

#### 1. Running Configuration
- The **running configuration** is stored in the device’s **RAM** (Random Access Memory).
- This configuration reflects the current operational state of the device. Any changes made in **global configuration mode** are immediately applied to the running configuration.
- **Volatile Memory:** Since it resides in RAM, any power loss will result in the loss of all configurations stored in the running configuration.

#### 2. Startup Configuration
- The **startup configuration** is stored in **nonvolatile memory** (NVRAM). This means it retains the configuration even when the device is powered off or rebooted.
- This file holds the configuration that the device will use upon startup.

### Saving Configurations

To ensure that your configuration changes are preserved across reboots, you must copy the running configuration to the startup configuration. This can be done with the following command:

```plaintext
Router#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

#### Command Breakdown:
- **`copy running-config startup-config`**: This command initiates the process of copying the current running configuration to the startup configuration.
- **Destination filename [startup-config]?**: This prompt allows you to specify a different filename if desired, but you can press Enter to accept the default (startup-config).
- **Building configuration...**: Indicates that the copying process is underway.
- **`[OK]`**: Confirms that the operation was successful.

### Importance of Saving Configuration
- Regularly saving the running configuration to the startup configuration is crucial for preventing data loss due to unexpected power outages or reboots.
- It ensures that all configuration changes are retained and the device starts with the correct settings after a restart.

This practice is essential for maintaining network stability and continuity in operations.

# Transport Layer Explanation – Layer 4 of the OSI Model

### Transport Layer Explanation – Layer 4 of the OSI Model

The **Transport Layer** is the fourth layer of the **OSI (Open Systems Interconnection)** model, which provides a framework for understanding how data is transmitted across a network. This layer plays a crucial role in ensuring reliable and efficient communication between applications running on different hosts.

### Role of the Transport Layer

The Transport Layer is responsible for:

1. **End-to-End Communication**: It establishes a communication path between the sender and the receiver, ensuring that data is delivered from one application to another across the network.

2. **Segmentation and Reassembly**: The Transport Layer takes larger messages from the Application Layer and breaks them into smaller segments for transmission. Once received, it reassembles these segments back into the original message.

3. **Logical Communication**: It provides logical communication between applications on different hosts by adding a transport header to the raw data. This header contains important information, such as source and destination port numbers, which are used to direct the segments to the appropriate applications.

4. **Error Detection and Correction**: Depending on the protocol used, the Transport Layer can provide mechanisms for error detection and correction, ensuring that the data arrives intact and in the correct order.

### Protocol Data Unit (PDU)

In the Transport Layer, the PDU is referred to as a **Segment**. This segmentation allows for more manageable data transmission over the network, accommodating the limitations of underlying network devices.

### Interaction with Other OSI Layers

- **Upper Layers**: The Transport Layer works closely with the Application Layer, Presentation Layer, and Session Layer. These layers are responsible for preparing and sending raw data.
  
- **Lower Layers**: The Transport Layer interacts with the Network Layer, Data Link Layer, and Physical Layer, which handle the encapsulation and transmission of data through the network.

### Protocols in the Transport Layer

The most common protocols at the Transport Layer are:

1. **Transmission Control Protocol (TCP)**
   - **Connection-Oriented**: TCP establishes a connection before transmitting data, ensuring reliable delivery.
   - **Guaranteed Delivery**: It uses mechanisms such as acknowledgments and retransmissions to ensure that all data segments are received and assembled correctly.
   - **Flow Control**: TCP regulates the flow of data to prevent overwhelming the receiving device.

2. **User Datagram Protocol (UDP)**
   - **Connectionless**: UDP sends data without establishing a connection, making it faster but less reliable than TCP.
   - **No Error Correction**: There is no guarantee of delivery, order, or error correction, making UDP suitable for applications where speed is critical, and occasional data loss is acceptable (e.g., video streaming, online gaming).
  
### Port Numbers

Each application is assigned a unique **port number** that helps differentiate the type of data being transmitted. This port number is included in the transport header of the segment. For example:

- **HTTP**: Port 80
- **HTTPS**: Port 443
- **SMTP**: Port 25
- **POP3**: Port 110

When a segment reaches its destination, the Transport Layer uses the port number to direct the data to the appropriate application. If the received protocol does not match the expected protocol for that application, the data will be discarded.

In summary, the Transport Layer is essential for managing data transmission across networks, providing critical functions like segmentation, error detection, and ensuring that data reaches the correct application through the use of port numbers. By utilizing protocols like TCP and UDP, it facilitates both reliable and fast communication, tailored to the needs of various applications.

![image](https://github.com/user-attachments/assets/29a1efb6-ad32-4d2d-8008-e52aa9ea4e75)


# Network Ports Explained

### Ports Explained

A **port** is a 16-bit number used in computer networking to identify specific applications and services running on a host. This number helps to facilitate communication between devices on a TCP/IP network, allowing different applications to share the same IP address without conflicts.

### How Ports Work

When applications communicate over a network, they use ports to manage the traffic. Each application that provides a service opens a port on the local computer and listens for incoming connection requests. Here’s how it works:

1. **Server Side**:
   - Applications such as **FTP**, **HTTP**, and **SMTP** servers listen on specific ports for incoming requests. For example:
     - **FTP** servers use port **21**.
     - **HTTP** servers use port **80**.
     - **HTTPS** servers use port **443**.

2. **Client Side**:
   - A client application sends requests to a server by specifying the server’s IP address and the corresponding port number. The client can choose any locally unused port number for its outgoing communication.

#### Example

Consider a scenario where a host with an IP address of **192.168.0.50** wants to communicate with an FTP server:

![image](https://github.com/user-attachments/assets/d370ffc6-f2a2-44d3-ada1-a5be8661fc18)


- The client sends a request to the FTP server’s IP address (e.g., **192.168.0.100**) on port **21** (the default port for FTP).
- The client uses a locally available port, say **1200**, for this communication.
- The FTP server processes the request and sends the response back to the client at **192.168.0.50:1200**.

In this example, the communication is established using a combination of the server’s IP address and port, along with the client’s IP address and port. The unique combination of these values is referred to as a **socket**. In this case, the socket would be represented as **192.168.0.50:1200**.

### Port Number Ranges

Port numbers range from **0 to 65535** and are categorized into different groups:

- **Well-Known Ports (0-1023)**: These ports are reserved for specific, widely-used services and applications. For example:
  - **Port 21**: FTP
  - **Port 22**: SSH
  - **Port 25**: SMTP
  - **Port 53**: DNS
  - **Port 80**: HTTP
  - **Port 443**: HTTPS

- **Registered Ports (1024-49151)**: These ports can be registered for specific applications but are not as universally recognized as well-known ports. Developers can register these ports for use by their applications.

- **Dynamic or Private Ports (49152-65535)**: These ports are typically used for private or temporary purposes and can be assigned dynamically by the operating system for applications needing a port for a short time.

In summary, ports are essential for enabling applications to communicate effectively over a network. By specifying source and destination port numbers in packet headers, along with IP addresses, TCP and UDP ensure that data is routed to the appropriate applications on each host. The combination of an IP address and a port number, known as a socket, is crucial for establishing connections and enabling seamless communication between devices.

# Transmission Control Protocol (TCP) Explained

### Transmission Control Protocol (TCP)

One of the primary protocols in the TCP/IP suite is **Transmission Control Protocol (TCP)**. It plays a crucial role in ensuring reliable and ordered delivery of data between applications running on hosts within a TCP/IP network. Because of its reliability, TCP is commonly used by applications that require consistent data transmission, such as **FTP**, **SSH**, **SMTP**, and **HTTP**.

### Key Characteristics of TCP

1. **Connection-Oriented**:
   - Before any data is transmitted, TCP establishes a connection between two hosts through a process known as the **three-way handshake**. This involves three steps:
     - **SYN**: The client sends a synchronization (SYN) packet to the server to initiate a connection.
     - **SYN-ACK**: The server responds with a synchronization acknowledgment (SYN-ACK) packet.
     - **ACK**: The client sends an acknowledgment (ACK) packet back to the server, completing the handshake.

2. **Reliable Delivery**:
   - TCP ensures that data is delivered reliably. It uses **sequence numbers** to keep track of the order of bytes sent from each host, enabling the receiver to reconstruct the data in the correct sequence. If any data is lost during transmission, TCP will retransmit that data based on the acknowledgment numbers received from the recipient.

3. **Data Transfer and Connection Termination**:
   - Once the connection is established, the data transfer phase begins. After all data has been sent and acknowledged, the connection is terminated through a process called **four-way handshake**.

### TCP Header Structure

The TCP header can be up to **24 bytes** long and includes several critical fields:

| Field                  | Description                                                                                         |
|------------------------|-----------------------------------------------------------------------------------------------------|
| **Source Port**        | The port number of the application on the host sending the data.                                   |
| **Destination Port**   | The port number of the application on the host receiving the data.                                 |
| **Sequence Number**    | Used to identify each byte of data and ensure proper order during transmission.                     |
| **Acknowledgment Number** | The next sequence number that the receiver expects to receive, confirming receipt of previous data. |
| **Header Length**      | The size of the TCP header, measured in 32-bit words.                                             |
| **Reserved**           | Reserved for future use, always set to 0.                                                          |
| **Flags**              | Control flags used to manage the session (e.g., SYN, ACK, FIN).                                   |
| **Window Size**        | The size of the sender's receive window, indicating how much data it can accept at once.          |
| **Checksum**           | Used for error-checking the header and data to ensure integrity.                                   |
| **Urgent Pointer**     | Indicates the offset from the current sequence number where the segment of non-urgent data begins. |
| **Options**            | Various TCP options, such as Maximum Segment Size (MSS) and Window Scaling.                        |

### Note

TCP operates at the **Transport Layer (Layer 4)** of the OSI model, providing essential functionalities that facilitate reliable communication between applications on different hosts. Its robust features make it a fundamental protocol for many critical applications in networking.

# TCP Three-Way Handshake

Since TCP is a connection-oriented protocol, a connection needs to be established before two devices can communicate. TCP uses a process called the three-way handshake to negotiate the sequence and acknowledgement fields and start the session. 

![image](https://github.com/user-attachments/assets/5ec6e50d-38b5-467d-a21b-78a69260446a)

As the name implies, the three way handshake process consists of three main steps:

1. Host A initiates a connection by sending the TCP SYN packet to the destination host. The packet contains the random sequence number (e.g., 5432) which marks the beginning of the sequence numbers for data that Host A will transmit.

2. The Server receives the packet and responds with its own sequence number. The response also includes the ack number, which is Host A's sequence number incremented by 1 (+1).

3. Host A acknowledges the response of the Server by sending the acknowledgement number, which is the Server's sequence number incremented by 1 (+1).

An illustration with the numbers included:

![image](https://github.com/user-attachments/assets/d352daab-8f00-4d80-ae54-dc22ca351fa8)

After the data transmission process is finished, TCP will terminate the connection between the two endpoints. This four-step process is illustrated below:

![image](https://github.com/user-attachments/assets/5b5a87b9-dd04-488d-b27a-c3e06b1c8f73)

1. The client application that wants to close the connection sends a TCP segment with the FIN (Finished) flag set to 1.

2. The server receives the TCP segment and acknowledges it with the ACK segment.

3. Server sends its own TCP segment with the FIN flag set to 1 to the client to terminate the connection.

4. The client acknowledges the server's FIN segment and closes the connection.

# UDP (User Datagram Protocol) Explained

Another key protocol in the TCP/IP suite is the User Datagram Protocol (UDP). UDP serves as a simplified alternative to TCP, enabling data delivery between applications on hosts within a TCP/IP network. Unlike TCP, however, UDP does not order or guarantee the sequence of arriving segments, classifying it as an *unreliable* protocol. Additionally, UDP is considered *connectionless* because it does not establish a virtual connection between endpoints before data transfer.

Due to its minimal features compared to TCP, UDP consumes fewer network resources. This makes it well-suited for specific application types:

- **Applications tolerant of data loss**: VoIP (Voice over IP) often uses UDP because lost packets are not retransmitted, reducing delay and preserving voice quality.
- **Applications with built-in recovery**: Network File System (NFS) uses UDP since it manages data recovery through its own application layer code.

The UDP header is concise, just 8 bytes, and includes the following fields:

**UDP Header Fields**:

- **Source port**: Port number of the sending application.
- **Destination port**: Port number of the receiving application.
- **Length**: Size of the UDP header and data.
- **Checksum**: Error-checking for the header and data fields.

> **Note**: UDP operates at the Transport Layer (Layer 4) of the OSI model.

# IP Header

An IP header is a prefix in each IP packet that contains essential routing and packet information, such as IP version, packet length, source and destination IP addresses, and more. Each field in the header plays a role in managing packet delivery across networks. Below are the key fields within an IP header:

![image](https://github.com/user-attachments/assets/b14a005b-2951-46b9-b7a4-13ec4fa2f897)


**IP Header Fields:**

- **Version**: Indicates the IP protocol version (4 for IPv4).
- **Header Length**: Specifies the length of the header in 32-bit words, with a minimum of 20 bytes and a maximum of 60 bytes.
- **Priority and Type of Service**: Determines how the datagram should be handled. The first three bits set the priority, influencing how routers manage packet transmission.
- **Total Length**: The complete length of the packet (header and data combined). IP packet lengths range from 20 bytes to 65,535 bytes.
- **Identification**: Differentiates fragmented packets from distinct datagrams, aiding in reassembly if fragmentation occurs.
- **Flags**: Control and identify packet fragments.
- **Fragment Offset**: Helps in reassembling fragments, specifying the order of fragmented packets if the packet size exceeds frame capacity.
- **Time to Live (TTL)**: Limits the packet's lifespan. If the packet doesn’t reach its destination before the TTL value reaches zero, it is discarded, preventing packets from looping indefinitely.
- **Protocol**: Identifies the protocol used in the data section (e.g., TCP has protocol number 6, UDP is 17).
- **Header Checksum**: A checksum used to validate the header's integrity. If a router detects a checksum discrepancy, the packet is discarded.
- **Source IP Address**: The sender's IP address.
- **Destination IP Address**: The recipient’s IP address.
- **Options**: An optional field for additional information like security, testing, or debugging (often empty in standard IP headers).

**Example**: 

In a Wireshark-captured IP header, you might observe an IPv4 header with a length of 20 bytes, a protocol identifier for TCP, a TTL of 128, and clearly marked source and destination IP addresses. This information illustrates how the packet should be routed and delivered across a network.

![image](https://github.com/user-attachments/assets/d289c5bd-e049-4c1c-b622-414859761784)

# Unicast, Multicast, and Broadcast Addresses

Ethernet addresses fall into three main categories: unicast, multicast, and broadcast addresses. Each serves a specific purpose in network communication within a Local Area Network (LAN).

### 1. Unicast Addresses
Unicast addresses are used to communicate with a single LAN interface, representing one specific device on the network. A frame sent to a unicast address targets only the designated device, not multiple devices on the LAN. The unicast address typically matches the MAC address of the intended recipient device.

**Example**:  
When a computer sends a unicast frame to a printer’s MAC address, only the printer receives and processes the frame, while other devices ignore it.

![image](https://github.com/user-attachments/assets/8bfef8bb-5a67-4779-a61b-51401139c5b7)

### 2. Multicast Addresses
Multicast addresses enable communication with a group of devices within a LAN. When a frame is sent to a multicast address, it is forwarded to all members of that multicast group. This type of address is useful for applications requiring group communication, such as video conferencing or protocol updates.

**Characteristics**:
- Multicast addresses have a value of 1 in the least-significant bit of the first octet in the destination address. This bit allows network switches to recognize and distinguish multicast frames from unicast frames.

- **Example**: `01:00:0C:CC:CC:CC` is an Ethernet multicast address used by CDP (Cisco Discovery Protocol).

![image](https://github.com/user-attachments/assets/38504a44-5bbd-48c4-9269-d402d468f8e8)

### 3. Broadcast Addresses
Broadcast addresses target all devices on a LAN segment, ensuring that a frame reaches every connected device. Frames sent to a broadcast address are flooded out of all switch ports except the one where the frame originated.

**Characteristics**:
- The broadcast address is represented by `FF:FF:FF:FF:FF:FF`, a pattern of all binary ones.

- **Example**: A DHCP Discover message is sent to the broadcast address so that all devices, particularly DHCP servers, can receive and respond to it.

![image](https://github.com/user-attachments/assets/deb4b3d7-edc4-42bd-ad44-706907009ec9)

These Ethernet address types—unicast, multicast, and broadcast—help efficiently route data within a LAN, whether communicating with a single device, a specific group, or all devices on the network.

# Types of IP Addresses

IP addresses are divided into three main types—unicast, multicast, and broadcast—each with unique operational characteristics for specific communication needs within a network.

### 1. Unicast IP Addresses
Unicast IP addresses are designated for one-to-one communication and are assigned to individual interfaces. These addresses are used to send packets directly to a single, specified host on the network.

**Example**:  
When a host wants to communicate with a server, it sends the packet to the unicast IP address of the server, such as `192.168.0.150`. This directs the data solely to the intended device, ensuring precise one-to-one communication.

![image](https://github.com/user-attachments/assets/a502d723-9335-42fc-8081-76f9841b12d0)

### 2. Multicast IP Addresses
Multicast IP addresses enable one-to-many communication. Packets sent to a multicast IP address are directed to multiple hosts subscribed to a multicast group. Routers manage the distribution of multicast packets by forwarding them only to network segments with devices that have subscribed to the multicast group, while other hosts ignore them.

**Example**:  
If a router (R1) sends a packet to the multicast address `224.0.0.9`—used by RIPv2 (Routing Information Protocol version 2)—only routers on the network that are subscribed to this multicast address will process the packet. Other devices, like regular hosts, discard it.

![image](https://github.com/user-attachments/assets/9a2233e4-c174-435e-9be2-f5a7cc5dce01)


### 3. Broadcast IP Addresses
Broadcast IP addresses are used for one-to-everybody communication within a broadcast domain. A broadcast packet reaches all hosts in the same network segment, making it ideal for network-wide announcements or discovery messages.

![image](https://github.com/user-attachments/assets/e68ccc8f-9790-4811-b318-dca1f4642eed)


**Types of Broadcast Addresses**:
- **Directed Broadcast**: The address where all host bits are set to 1 for a specific subnet. For example, for the network `192.168.30.0` with a subnet mask of `255.255.255.0`, the directed broadcast address would be `192.168.30.255`.
- **Local Broadcast**: The address `255.255.255.255` is used to send a packet to all devices on the local network.

**Example**:  
When router R1 sends a packet to `192.168.30.255`, all hosts within the `192.168.30.0/24` subnet will receive and process the packet.

These IP address types—unicast, multicast, and broadcast—are integral to directing traffic within IP networks, enabling targeted or broad communication as needed.

# What is IPv4 Address and its Role in the Network?

**IPv4 (Internet Protocol version 4)** is a 32-bit address used to uniquely identify a network interface on a device, allowing it to communicate with other devices on a network or the internet. Part of the TCP/IP suite, IPv4 is the standard protocol for device communication on the internet. 

### IPv4 Address Format
IPv4 addresses consist of four decimal numbers, each separated by a period, in what’s known as “dotted decimal format.” Each section, or “octet,” is 8 bits long, allowing each number to range from 0 to 255. For example, the IPv4 address `192.168.10.100` in binary is:

`11000000.10101000.00001010.01100100`

![image](https://github.com/user-attachments/assets/01e288a9-ad38-4be0-87ef-463e21605dc9)


This format allows for an address space from `0.0.0.0` to `255.255.255.255`, totaling over 4 billion unique addresses.

IPv4 addresses are divided into **two parts**:
- **Network Part**: The left-most bits identify the specific network. For instance, in the address `192.168.10.100` with a subnet mask of `/24`, the first 24 bits represent the network part.

![image](https://github.com/user-attachments/assets/0ab030c3-6cfc-41c3-aa55-344f371127db)

- **Host Part**: The remaining bits on the right identify a specific device (or host) on that network.

Devices sharing the same network part can communicate directly, without needing traffic to be routed externally.

### IPv4 Address Allocation
IPv4 addresses can be allocated **statically** or **dynamically**:
- **Static IP**: Manually assigned to a device and is best suited for routers, switches, and servers to maintain consistent addresses.
- **Dynamic IP**: Assigned automatically using the Dynamic Host Configuration Protocol (DHCP) and is ideal for end-user devices like PCs, where addresses may change periodically.

### Types of IPv4 Addresses
IPv4 addresses are divided into **public** and **private** types:
- **Public IP Address**: Routable on the internet and assigned by an Internet Service Provider (ISP) for external communication.
- **Private IP Address**: Used within private networks for local communication. These addresses are not routable on the internet and fall within specific address ranges, such as `192.168.0.0/16`.

IPv4 provides the foundation for internet communication, handling both external and internal network traffic by identifying and directing data between billions of devices.

# Converting the Decimal IP Address to Binary

IP addresses can be represented in either **decimal** or **binary** notation. While we often read and use IP addresses in decimal format, network devices only interpret them in **binary**, requiring us to know how to convert an IP address from decimal to binary.

### Decimal IP Address Format
IPv4 addresses are typically written as four decimal numbers (each ranging from 0 to 255) separated by periods. Each section, or **octet**, is 8 bits long, representing one byte of the 32-bit IPv4 address. 

### Binary Number System
The **binary system** is based on powers of 2, using only two digits, 0 and 1. Each position represents a power of 2, with the most significant bit (MSB) on the left and the least significant bit (LSB) on the right.

Binary Place Values (Powers of 2):
- \(2^7 = 128\)
- \(2^6 = 64\)
- \(2^5 = 32\)
- \(2^4 = 16\)
- \(2^3 = 8\)
- \(2^2 = 4\)
- \(2^1 = 2\)
- \(2^0 = 1\)

### Converting a Decimal IP Address to Binary
Let's break down the steps using an example IP address: **192.168.32.47**

#### Conversion Process:
1. **Identify each octet in decimal**: 192, 168, 32, and 47.
2. **Convert each octet to binary** by comparing it to the powers of 2.

**Example Conversion of Octet 168:**
- Start with the most significant bit (128) and determine if it fits into 168. If so, write “1” and subtract; if not, write “0.”
- **Calculation Steps**:
  - \(168 - 128 = 40\) → **1**
  - \(40 - 64 = -24\) → **0**
  - \(40 - 32 = 8\) → **1**
  - \(8 - 16 = -8\) → **0**
  - \(8 - 8 = 0\) → **1**
  - Remaining values (4, 2, 1) all produce a “0.”

- **Binary Result for 168**: `10101000`

#### Complete Conversion
Using this method, the binary equivalents for each octet in `192.168.32.47` are:
- **192** → `11000000`
- **168** → `10101000`
- **32** → `00100000`
- **47** → `00101111`

### Final Binary IP Address
The binary representation of **192.168.32.47** is:
`11000000.10101000.00100000.00101111`

### Summary
This process allows for translating any IPv4 address into binary form, facilitating clearer understanding of subnetting, routing, and other essential networking functions that rely on binary IP addressing.

# Subnet Mask Explained

An IP address is divided into **two parts**: the **network part** and the **host part**. The network part identifies the specific network, while the host part identifies individual devices within that network. For a **Class A IP address**, the default subnet mask is **8 bits long** (`255.0.0.0`), which means the first 8 bits of the IP address represent the network, and the remaining 24 bits represent the host.

### The Role of the Subnet Mask
The **subnet mask**, also a 32-bit number, uses a series of **1s** and **0s** to indicate which part of the IP address is allocated to the network and which to the host. In binary form, **1s** represent the network portion, and **0s** represent the host portion. This division allows computers to differentiate between devices in the same network and those in different networks.

### Determining the Network Using Binary AND
Computers use **binary AND** operations to calculate the network address. This process involves:
1. **Converting the IP address and subnet mask to binary.**
2. **Applying the AND operation** between each corresponding bit of the IP address and subnet mask.

Example:
- **IP address**: `10.0.0.1` → `00001010.00000000.00000000.00000001`
- **Subnet mask**: `255.0.0.0` → `11111111.00000000.00000000.00000000`

When we perform a binary AND operation on the two, the network address (or **network number**) is determined. The result is `10.0.0.0`, meaning that any IP starting with `10` falls within the same network range: **10.0.0.0 – 10.255.255.255**.

### Slash Notation
In addition to dotted decimal format, subnet masks are often represented in **slash notation**. Slash notation includes a slash (`/`) followed by the count of **1s** in the subnet mask, representing the network portion length.

For example:
- **255.0.0.0** in binary: `11111111.00000000.00000000.00000000`
- Number of **1s**: 8
- **Slash notation**: `/8`

Thus, a Class A IP address with a default subnet mask of **255.0.0.0** can be written as `10.0.0.1/8`. This notation is commonly used in IP addressing and subnetting to denote network sizes in a more concise format.

# Classes of IP Addresses

The **TCP/IP protocol suite** defines five **IP address classes**—Class A, B, C, D, and E—each with a specific range of valid IP addresses. These classes are differentiated by the **value of the first octet**, which determines their intended use. The first three classes (A, B, and C) are used for assigning IP addresses to hosts. Class D is reserved for **multicast** purposes, while Class E is designated for **experimental** uses.

### Purpose of IP Address Classes
The class-based IP addressing system was initially developed to accommodate networks of varying sizes:
- **Class A**: Designed for a small number of networks with a **very large number of hosts**.
- **Class C**: Intended for a large number of networks with **smaller numbers of hosts**.

### Overview of IP Address Classes
Each IP address class determines how many bits are used for the **network** and **host portions**:
- **Class A**: Uses the first **8 bits** for the network part and the remaining **24 bits** for the host. An IP address like **10.50.120.7** is Class A, with **10** representing the network part. For two devices to be on the same Class A network, they must share the same first octet (e.g., **10.x.x.x**).
  
- **Class B**: Uses the first **16 bits** for the network part, and the last **16 bits** for the host. For instance, the IP **172.16.55.13** is a Class B address, where **172.16** is the network part, and **55.13** represents the host.
  
- **Class C**: Allocates the first **24 bits** to the network part and the final **8 bits** to the host, allowing for many small networks. 

### Examples of IP Addresses by Class
1. **10.50.120.7** (Class A) – **10** identifies the network; **50.120.7** identifies the host.
2. **172.16.55.13** (Class B) – **172.16** is the network part, and **55.13** is the host part.

### Modern Addressing with CIDR
Although the class-based addressing system is largely **outdated**, replaced by **Classless Inter-Domain Routing (CIDR)**, understanding it is still valuable for foundational networking concepts. CIDR removes the restriction of fixed network portions, allowing for more flexible subnetting.

### Special IP Address Ranges
Certain IP address ranges are reserved for specific functions:
- **0.0.0.0/8**: Used to reference the **local network**.
- **127.0.0.0/8**: Reserved for **loopback addresses**, typically **127.0.0.1**, used for self-testing.
- **169.254.0.0/16**: Known as **link-local** or **APIPA addresses**, automatically assigned to devices unable to obtain a valid IP from a DHCP server.