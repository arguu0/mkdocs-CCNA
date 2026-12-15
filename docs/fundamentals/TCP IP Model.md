# TCP/IP Model

## 1\. Introduction

The **TCP/IP Model** is a networking framework that describes how devices communicate across interconnected networks.

TCP/IP stands for **Transmission Control Protocol / Internet Protocol**.

Unlike the seven-layer OSI model, the traditional TCP/IP model uses four layers.

It is based on the protocols used by the Internet.

## 2\. Four Layers of the TCP/IP Model

|Layer|Name|Main Function|
|-|-|-|
|4|Application|Provides network services to applications|
|3|Transport|End-to-end communication|
|2|Internet|Logical addressing and routing|
|1|Network Access|Framing and physical transmission|

## 3\. TCP/IP Layers

### Layer 1 – Network Access Layer

Responsible for transmitting data over the local network medium.

**Main Responsibilities**

* Framing.
* MAC addressing.
* Media access.
* Physical signal transmission.

**Technologies**

* Ethernet.
* Wi-Fi.
* Fiber-optic Ethernet.

**Devices**

* Switches.
* Network interfaces.
* Wireless access points.

**PDU:** Frame / Bits

### Layer 2 – Internet Layer

Responsible for logical addressing and routing packets between networks.

**Main Responsibilities**

* IP addressing.
* Packet forwarding.
* Routing between networks.

**Protocols**

|Protocol|Purpose|
|-|-|
|IPv4|Logical addressing and packet delivery|
|IPv6|Next-generation IP addressing|
|ICMP|Error reporting and diagnostics|
|IPsec|Security for IP communication|

**Device:** Router

**PDU:** Packet

### Layer 3 – Transport Layer

Provides end-to-end communication between applications.

**Main Responsibilities**

* Segmentation and reassembly.
* Port addressing.
* Connection management.
* Reliable or best-effort data delivery.

**Protocols**

|Protocol|Purpose|
|-|-|
|TCP|Reliable, connection-oriented transport|
|UDP|Connectionless, best-effort transport|

**PDU:**

* TCP: Segment
* UDP: Datagram

### Layer 4 – Application Layer

Provides network services and protocols used by applications.

It combines the functions of the OSI Application, Presentation, and Session layers.

**Common Protocols**

|Protocol|Purpose|
|-|-|
|HTTP / HTTPS|Web communication|
|FTP|File transfer|
|SMTP|Sending email|
|POP3 / IMAP|Receiving and accessing email|
|DNS|Domain name resolution|
|DHCP|Automatic IP configuration|
|SSH|Secure remote access|
|SNMP|Network monitoring and management|

**PDU:** Data

\---

## 4\. OSI vs. TCP/IP Model

|OSI Model|TCP/IP Model|
|-|-|
|Application (L7)|Application|
|Presentation (L6)|Application|
|Session (L5)|Application|
|Transport (L4)|Transport|
|Network (L3)|Internet|
|Data Link (L2)|Network Access|
|Physical (L1)|Network Access|

### Key Differences

|OSI|TCP/IP|
|-|-|
|Seven layers|Four layers in the traditional model|
|Reference model|Protocol architecture and model|
|Developed by ISO|Developed through the ARPA/DoD research program|
|Protocol-independent framework|Built around the TCP/IP protocol suite|
|Separates Session, Presentation, and Application|Combines them into Application|

## 5\. Encapsulation in TCP/IP

When data is sent, each layer adds information required for communication.

Example:

1. Application Layer: Creates application data.
2. Transport Layer: Adds TCP or UDP header.
3. Internet Layer: Adds IP header.
4. Network Access Layer: Adds frame header and trailer.
5. Physical transmission: Sends bits as signals.

### Encapsulation Example

```text
Application Data
       |
       v
TCP/UDP Header + Data
       |
       v
IP Header + Segment/Datagram
       |
       v
Frame Header + Packet + Trailer
       |
       v
Bits (Physical Transmission)
```

At the receiving device, the process is reversed through decapsulation.

## 6\. OSI and TCP/IP Layer Mapping

|Function|OSI Layer|TCP/IP Layer|
|-|-|-|
|Application services|Application|Application|
|Data formatting and encryption|Presentation|Application|
|Session management|Session|Application|
|TCP / UDP|Transport|Transport|
|IP routing|Network|Internet|
|Ethernet framing|Data Link|Network Access|
|Signal transmission|Physical|Network Access|



