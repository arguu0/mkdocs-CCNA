# Open Systems Interconnection (OSI) Model

## 1\. Introduction

The **OSI Model** is a conceptual framework developed by the International Organization for Standardization (ISO). It describes how data travels between network devices through seven layers.

### Why Do We Need the OSI Model?

* Provides a standard framework for understanding network communication.
* Helps different vendors develop interoperable products.
* Divides complex network communication into manageable layers.
* Helps troubleshoot network problems systematically.

### History of Networking Models

|Organization|Model|Purpose|
|-|-|-|
|IBM|Systems Network Architecture (SNA)|IBM's networking architecture|
|ISO|OSI Model|Standardized framework for network communication|
|DoD|TCP/IP Model|Protocol suite for internetwork communication|

The OSI reference model was published as an international standard in 1984.

## 2\. Seven Layers of the OSI Model

|Layer|Name|PDU|Main Function|
|-|-|-|-|
|7|Application|Data|Network services for applications|
|6|Presentation|Data|Translation, encryption, compression|
|5|Session|Data|Session management|
|4|Transport|Segment / Datagram|End-to-end transport|
|3|Network|Packet|Logical addressing and routing|
|2|Data Link|Frame|Framing and MAC addressing|
|1|Physical|Bits|Signal transmission|

### Layer Mnemonics

**Layer 7 → Layer 1 (Top to Bottom)**

All People Seem To Need Data Processing.

**Layer 1 → Layer 7 (Bottom to Top)**

Please Do Not Throw Sausage Pizza Away.

### Upper and Lower Layers

* **Upper Layers (L5–L7):** Focus on application-related services, sessions, and data representation.
* **Lower Layers (L1–L4):** Focus on physical transmission, addressing, routing, and end-to-end delivery.

\---

## 3\. Layer 1 – Physical Layer

The Physical Layer transmits raw binary bits (0s and 1s) through physical or wireless media.

### Main Responsibilities

* Bit transmission and representation.
* Data rate and synchronization.
* Physical connections and topology.
* Transmission modes: simplex, half-duplex, and full-duplex.

### Devices and Components

* Cables and connectors.
* Hub: Repeats incoming signals to other ports.
* Repeater: Regenerates signals to extend transmission distance.
* NIC: Provides a network interface for a device.

### Signaling Methods

* Electrical signals: Copper cables.
* Light pulses: Fiber-optic cables.
* Radio frequency signals: Wireless communication.

**PDU: Bits**

**Troubleshooting:** Check cables, connectors, link lights, and physical interfaces.

\---

## 4\. Layer 2 – Data Link Layer

The Data Link Layer organizes data into frames and handles communication over a Layer 2 network using MAC addresses.

### Main Responsibilities

**LLC (Logical Link Control)**

* Provides an interface between the Data Link Layer and Network Layer.
* Identifies and supports Network Layer protocols.

**MAC (Media Access Control)**

* Handles access to the transmission medium.
* Defines MAC addressing and media access methods.

### Ethernet Frame Structure

An Ethernet frame contains:

1. Header: Source and destination MAC addresses.
2. Payload: Encapsulated data.
3. Trailer: Frame Check Sequence (FCS) for error detection.

### MAC Addressing

A MAC address identifies a network interface at Layer 2.

* 48 bits (6 bytes).
* Usually represented in hexadecimal.
* Each octet contains 8 bits.

Example: `00:0A:95:9D:68:16`

**Note:** MAC addresses are commonly assigned to network interfaces, but can be changed or randomized.

### Layer 2 Devices

* Switch: Learns MAC addresses and forwards frames using its MAC address table.
* Bridge: Connects and filters traffic between Layer 2 segments.

**PDU: Frame**

\---

## 5\. Layer 3 – Network Layer

The Network Layer handles logical addressing and forwards packets between different IP networks.

### Main Responsibilities

* Logical addressing using IPv4 and IPv6.
* Routing between networks.
* Packet forwarding based on destination IP addresses.

### IP Addressing

An IP address is a logical address assigned to a network interface.

Examples:

* IPv4: `192.168.1.1`
* IPv6: `2001:db8::1`

### Layer 3 Devices

* Router: Connects different IP networks and forwards packets using a routing table.
* Layer 3 Switch: Performs Layer 2 switching and Layer 3 routing.

### Common Protocols

|Protocol|Purpose|
|-|-|
|IPv4 / IPv6|Logical addressing and packet delivery|
|ICMP|Error reporting and network diagnostics|
|OSPF|Dynamic routing protocol|
|BGP|Exchanges routing information between autonomous systems|

**PDU: Packet**

\---

## 6\. Layer 4 – Transport Layer

The Transport Layer provides end-to-end communication between applications on different devices.

### Main Responsibilities

* Segmentation and reassembly.
* Flow control.
* Error recovery.
* Application identification using port numbers.

### TCP vs. UDP

**TCP (Transmission Control Protocol)**

* Connection-oriented.
* Reliable and ordered data delivery.
* Uses acknowledgments and retransmissions.
* Provides flow control.

Common uses: HTTP/1.1, HTTP/2, SMTP, FTP, SSH.

**UDP (User Datagram Protocol)**

* Connectionless.
* Best-effort delivery.
* No built-in acknowledgment or retransmission.
* Lower protocol overhead.

Common uses: DNS, DHCP, VoIP, online gaming, and QUIC.

|TCP|UDP|
|-|-|
|Connection-oriented|Connectionless|
|Reliable delivery|Best-effort delivery|
|Ordered delivery|No ordering guarantee|
|Acknowledgments|No built-in acknowledgments|
|Retransmission|No built-in retransmission|

### Port Numbers

Port numbers identify application processes or services.

* Range: 0–65535.
* 16-bit numbers.
* TCP and UDP use separate port spaces.

|Service|Port|Transport|
|-|-:|-|
|FTP Control|21|TCP|
|SSH|22|TCP|
|DNS|53|TCP/UDP|
|DHCP Server|67|UDP|
|DHCP Client|68|UDP|
|HTTP|80|TCP|
|HTTPS|443|TCP|
|SMTP|25|TCP|
|POP3|110|TCP|
|IMAP|143|TCP|

### TCP Three-Way Handshake

TCP establishes a connection through three steps:

1. SYN: Client requests a connection.
2. SYN-ACK: Server acknowledges and responds.
3. ACK: Client acknowledges the response.

**PDU:**

* TCP: Segment
* UDP: Datagram

\---

## 7\. Layer 5 – Session Layer

The Session Layer manages communication sessions between applications.

### Main Responsibilities

* Session Establishment: Starts a communication session.
* Session Maintenance: Manages an active session.
* Session Termination: Ends the session.
* Dialog Control: Coordinates communication between devices.
* Synchronization: Uses checkpoints to coordinate long data transfers.

### Communication Modes

* Simplex: One-way communication.
* Half-duplex: Both directions, but not simultaneously.
* Full-duplex: Both directions simultaneously.

Examples associated with session-layer concepts: NetBIOS and RPC.

**PDU: Data**

\---

## 8\. Layer 6 – Presentation Layer

The Presentation Layer handles data representation so communicating systems can interpret information correctly.

### Main Responsibilities

**Translation**

* Converts data into compatible formats.
* Examples: ASCII, Unicode, JSON, XML.

**Encryption / Decryption**

* Encryption transforms readable data into ciphertext.
* Decryption converts ciphertext back into readable data.

**Compression / Decompression**

* Reduces data size for transmission or storage.
* Restores compressed data when needed.

### Common Data Formats

|Category|Examples|
|-|-|
|Images|JPEG, PNG, GIF|
|Audio|MP3|
|Video / Containers|MP4, AVI, MKV|
|Text Encoding|ASCII, Unicode|
|Data Formats|JSON, XML|

**Note:** TLS is commonly used to secure application communication, but it does not map neatly to one OSI layer.

**PDU: Data**

\---

## 9\. Layer 7 – Application Layer

The Application Layer provides network services and communication protocols used by applications.

**Important:** An application such as Chrome is not itself an application-layer protocol. HTTP and HTTPS are examples of application-layer protocols.

### Main Responsibilities

* Provides network services to applications.
* Supports resource sharing.
* Identifies and accesses network services.

### Common Protocols

|Protocol|Purpose|
|-|-|
|HTTP|Transfers web resources|
|HTTPS|Secure HTTP communication using TLS|
|FTP|Transfers files|
|SMTP|Sends email|
|POP3|Retrieves email|
|IMAP|Accesses and synchronizes email|
|DNS|Resolves domain names into IP addresses|
|DHCP|Automatically provides IP configuration|

**PDU: Data**

\---

## 10\. Encapsulation and Decapsulation

### Encapsulation

When data travels from Layer 7 down to Layer 1, each layer adds its own control information.

### Decapsulation

When data is received, each layer processes the corresponding information as data moves from Layer 1 up to Layer 7.

### PDU Transformation

|OSI Layer|PDU|
|-|-|
|Application|Data|
|Presentation|Data|
|Session|Data|
|Transport|Segment / Datagram|
|Network|Packet|
|Data Link|Frame|
|Physical|Bits|



