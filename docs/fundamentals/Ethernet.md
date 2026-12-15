# Ethernet Fundamentals

## 1\. Ethernet Overview

Ethernet is a family of networking technologies standardized as IEEE 802.3.

* Commonly used in wired LANs.
* Defines frame formats, addressing, and physical-layer specifications.
* Uses MAC addresses for local network communication.
* Supports different transmission speeds and media types.

## 2\. MAC Addresses

A Media Access Control (MAC) address is a Layer 2 address used to identify a network interface on a local network.

### MAC Address Structure

* Usually 48 bits (6 bytes) for traditional Ethernet MAC addresses.
* Written in hexadecimal.
* Example: `00:1A:2B:3C:4D:5E`

The first 24 bits commonly identify the assigned organizational identifier (OUI), while the remaining bits identify the interface within that assignment.

**Note:** MAC addresses can be changed or randomized through software. They are not necessarily permanent.

### Types of MAC Communication

* **Unicast:** One sender communicates with one destination.
* **Broadcast:** One sender communicates with all devices in the local broadcast domain.
* **Multicast:** One sender communicates with a selected group of receivers.

Common Ethernet broadcast MAC address:

`FF:FF:FF:FF:FF:FF`

## 3\. Ethernet Frame Structure

An Ethernet frame carries data across a Layer 2 network.

|Field|Size|Function|
|-|-:|-|
|Destination MAC|6 bytes|Identifies the receiving interface|
|Source MAC|6 bytes|Identifies the sending interface|
|EtherType / Length|2 bytes|Identifies the upper-layer protocol or payload length|
|Payload|46–1500 bytes for a traditional Ethernet frame|Carries upper-layer data|
|FCS|4 bytes|Detects transmission errors using CRC|

**Additional information:**

* The preamble and Start Frame Delimiter (SFD) help synchronize frame reception.
* They are transmitted before the Ethernet frame and are not included in the standard frame size.
* A VLAN-tagged Ethernet frame includes an additional 4-byte 802.1Q tag.

## 4\. Ethernet Frame Forwarding

A Layer 2 switch forwards Ethernet frames using its MAC address table.

### How a Switch Learns MAC Addresses

1. A frame arrives on a switch port.
2. The switch reads the source MAC address.
3. It associates that MAC address with the incoming port and VLAN.
4. The information is stored in its MAC address table.

### How a Switch Forwards Frames

1. The switch receives an Ethernet frame.
2. It checks the destination MAC address.
3. It searches its MAC address table.
4. If the destination is known, it forwards the frame through the associated port.
5. If the destination is unknown, it floods the frame out other eligible ports within the same VLAN.
6. Broadcast frames are also flooded within the VLAN, except through the incoming port.

## 5\. MAC Address Table

A MAC address table (also called a CAM table) stores information used by switches to forward frames.

Common information includes:

* MAC address
* VLAN
* Associated switch port
* Entry type (dynamic or static)

Example:

|MAC Address|VLAN|Port|
|-|-:|-|
|AA:AA:AA:AA:AA:AA|10|Fa0/1|
|BB:BB:BB:BB:BB:BB|10|Fa0/2|
|CC:CC:CC:CC:CC:CC|20|Fa0/3|

## 6\. Collision Domains vs. Broadcast Domains

### Collision Domain

A network segment in which devices could experience Ethernet transmission collisions.

* Hubs create a shared collision domain.
* Each switch port forms a separate collision domain.
* Full-duplex Ethernet eliminates collisions on the link.

### Broadcast Domain

A logical network area in which a Layer 2 broadcast is propagated.

* Switches forward broadcasts within the same VLAN.
* Routers separate broadcast domains by default.
* Each VLAN represents a separate broadcast domain.

## 7\. Ethernet Standards

Ethernet standards define supported speeds, transmission media, and physical-layer characteristics.

|Standard|Speed|Medium|
|-|-:|-|
|10BASE-T|10 Mbps|Twisted pair|
|100BASE-TX|100 Mbps|Twisted pair|
|1000BASE-T|1 Gbps|Twisted pair|
|10GBASE-T|10 Gbps|Twisted pair|

For the common copper Ethernet standards above, the typical maximum channel length is 100 meters under compliant cabling conditions.

## 8\. Duplex Modes

### Half-Duplex

* Devices can transmit and receive, but not simultaneously.
* Communication happens in one direction at a time.
* Associated with traditional shared Ethernet and hubs.

### Full-Duplex

* Devices can transmit and receive simultaneously.
* No Ethernet collisions occur on a full-duplex link.
* Commonly used in modern switched Ethernet networks.

## 9\. Speed and Duplex Negotiation

Ethernet devices can use autonegotiation to determine compatible link settings.

Autonegotiation can determine:

* Supported link speeds.
* Duplex capabilities.
* Other supported link features.

Both ends should have compatible settings. A speed or duplex mismatch can cause performance issues and communication errors.

