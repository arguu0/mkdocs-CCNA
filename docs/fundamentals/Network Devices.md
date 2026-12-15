# Network Devices

## 1\. End Devices

End devices (hosts) are devices that generate, send, or receive network data.

Examples:

* Desktop PCs and laptops
* Servers
* Printers
* IP phones
* Smartphones
* IP cameras

## 2\. Intermediary Devices

Intermediary devices connect end devices and help forward, control, or manage network traffic.

### Hub

* A Layer 1 device.
* Repeats incoming electrical signals to all other ports.
* Does not inspect MAC addresses.
* All connected devices share the same collision domain.
* Largely obsolete.

### Switch

* A traditional Layer 2 device.
* Forwards Ethernet frames using destination MAC addresses.
* Learns source MAC addresses and builds a MAC address table.
* Each switch port is its own collision domain in full-duplex operation.
* Commonly used to connect devices within a LAN.

### Router

* A Layer 3 device.
* Connects different IP networks.
* Forwards packets using destination IP addresses and a routing table.
* Separates broadcast domains by default.

### Wireless Access Point (AP)

* Provides wireless connectivity to a wired network.
* Allows wireless devices to communicate through Wi-Fi.
* Commonly operates at Layer 2 as a bridge between wireless and wired networks.

### Firewall

* Monitors and controls network traffic based on security rules.
* Can allow or deny traffic based on IP addresses, ports, protocols, and application information.
* May operate across multiple OSI layers.

### Repeater

* Regenerates or repeats signals to extend transmission distance.
* Operates at Layer 1.

### Bridge

* Connects network segments and filters frames using MAC addresses.
* Operates at Layer 2.
* A traditional switch can be considered a multiport bridge.

## 3\. Layer 2 Switch vs. Layer 3 Switch

|Layer 2 Switch|Layer 3 Switch|
|-|-|
|Forwards frames using MAC addresses|Forwards frames and routes packets|
|Operates primarily at Layer 2|Operates at Layers 2 and 3|
|Connects devices within a VLAN|Can route between VLANs|
|Uses a MAC address table|Uses MAC and IP routing information|

## 4\. Switch vs. Router

|Switch|Router|
|-|-|
|Connects devices within a LAN|Connects different IP networks|
|Forwards Ethernet frames|Forwards IP packets|
|Uses destination MAC addresses|Uses destination IP addresses|
|Maintains a MAC address table|Maintains a routing table|
|Separates collision domains per port|Separates broadcast domains by default|

## 5\. Network Interface Card (NIC)

A NIC is a hardware component that allows a device to connect to a network.

* Can provide wired Ethernet or wireless connectivity.
* Has a MAC address used for Layer 2 communication.
* Converts data between the host and network interface.
* May be integrated into the motherboard or installed separately.

## 6\. Modem and ONT

### Modem (Modulator-Demodulator)

* Converts signals between forms suitable for transmission over a communication medium.
* Commonly used in cable and DSL Internet connections.

### ONT (Optical Network Terminal)

* Terminates a fiber-optic connection at the customer's premises.
* Converts optical signals into electrical Ethernet signals.
* Commonly used in Fiber-to-the-Home (FTTH) connections.

