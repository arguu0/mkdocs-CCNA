# Network Models and Protocols

## 1\. Why Network Models Exist

Network models provide a structured way to understand how devices communicate.

**Benefits:**

* Breaks complex communication processes into smaller layers.
* Defines responsibilities for each layer.
* Helps different vendors develop interoperable technologies.
* Makes troubleshooting easier by isolating problems to particular layers.

## 2\. OSI Reference Model

The Open Systems Interconnection (OSI) model is a seven-layer reference model that describes how network communication works.

|Layer|Name|Main Function|Examples|
|-|-|-|-|
|7|Application|Provides network services to applications|HTTP, DNS, SMTP|
|6|Presentation|Data translation, encryption, compression|JPEG, ASCII, TLS-related functions|
|5|Session|Establishes, manages, and terminates communication sessions|Session management|
|4|Transport|End-to-end communication, segmentation, reliability, and ports|TCP, UDP|
|3|Network|Logical addressing and routing|IPv4, IPv6, ICMP|
|2|Data Link|Framing, MAC addressing, and local delivery|Ethernet, Wi-Fi|
|1|Physical|Transmits raw bits through a physical medium|Cables, connectors, electrical and optical signals|

### Layer 1: Physical

* Transmits raw bits over a communication medium.
* Defines electrical, optical, and radio signal characteristics.
* Deals with cables, connectors, and physical interfaces.

### Layer 2: Data Link

* Organizes bits into frames.
* Uses MAC addresses for local network communication.
* Provides error detection through mechanisms such as FCS.
* Ethernet switches primarily operate at this layer.

### Layer 3: Network

* Provides logical addressing using IP addresses.
* Determines paths between different networks.
* Routers operate primarily at this layer.

### Layer 4: Transport

* Provides communication between applications on different hosts.
* Uses port numbers to identify application processes.
* TCP provides reliable, ordered delivery.
* UDP provides connectionless communication without guaranteed delivery.

### Layer 5: Session

* Manages communication sessions.
* Handles session establishment, maintenance, and termination in the conceptual OSI model.

### Layer 6: Presentation

* Handles data representation and translation.
* Includes concepts such as encryption and compression.

### Layer 7: Application

* Provides network services used by applications.
* Includes protocols such as HTTP, DNS, FTP, and SMTP.

**Note:** The Session and Presentation layers are conceptual in the OSI model. Modern TCP/IP implementations do not always implement them as separate layers.

## 3\. TCP/IP Model

The TCP/IP model describes the architecture used by the Internet and modern IP networks.

|TCP/IP Layer|Main Function|Example Protocols|
|-|-|-|
|Application|Network services and application communication|HTTP, DNS, DHCP, SMTP|
|Transport|Process-to-process communication|TCP, UDP|
|Internet|Logical addressing and routing|IPv4, IPv6, ICMP|
|Network Access|Local network delivery and physical transmission|Ethernet, Wi-Fi|

## 4\. OSI vs. TCP/IP

|OSI Model|TCP/IP Model|
|-|-|
|7 layers|4 layers|
|Reference model|Protocol architecture|
|Separates Session and Presentation|Includes their functions in Application|
|Separates Data Link and Physical|Combines them into Network Access|

## 5\. Encapsulation and Decapsulation

### Encapsulation

The process of adding protocol information to data as it moves down the network layers before transmission.

Example:

1. Application data is generated.
2. Transport layer adds a TCP or UDP header, creating a segment or datagram.
3. Network layer adds an IP header, creating a packet.
4. Data Link layer adds a frame header and trailer.
5. Physical layer transmits the bits.

### Decapsulation

The reverse process performed by the receiving device.

1. Receives bits.
2. Reconstructs the Ethernet frame.
3. Processes the IP packet.
4. Processes the TCP segment or UDP datagram.
5. Delivers the application data.

## 6\. Protocol Data Units (PDU)

A PDU is the unit of data handled at a particular network layer.

|OSI Layer|PDU|
|-|-|
|Layers 7–5|Data|
|Layer 4|Segment (TCP) / Datagram (UDP)|
|Layer 3|Packet|
|Layer 2|Frame|
|Layer 1|Bits|

## 7\. Common Network Protocols

|Protocol|Main Function|
|-|-|
|Ethernet|Wired LAN communication|
|IP|Logical addressing and packet delivery|
|TCP|Reliable, connection-oriented transport|
|UDP|Connectionless transport|
|ICMP|Error reporting and network diagnostics|
|ARP|Resolves IPv4 addresses to MAC addresses on a local link|
|DNS|Resolves domain names to IP addresses|
|DHCP|Automatically assigns IP configuration to clients|



