# Network Topologies and Architectures

## 1\. Physical vs. Logical Topology

* **Physical topology:** Describes how network devices and cables are physically connected.
* **Logical topology:** Describes how data flows between devices, regardless of their physical connections.

## 2\. Types of Network Topologies

### Bus Topology

* All devices connect to a single shared communication cable (backbone).
* Data travels along the shared cable.
* A break in the backbone can disrupt the entire network.
* Historically used in early Ethernet networks.

### Star Topology

* All devices connect to a central device, usually a switch.
* Easy to manage, expand, and troubleshoot.
* Failure of the central device affects all connected devices.

### Extended Star Topology

* Multiple star networks connect through additional switches.
* Common in modern LAN environments.
* Allows networks to expand beyond a single central switch.

### Ring Topology

* Devices connect in a circular arrangement.
* Data travels from one device to another around the ring.
* A link or device failure can disrupt a basic ring unless redundancy is implemented.

### Mesh Topology

* Devices connect through multiple paths.
* Provides redundancy and fault tolerance.
* **Full mesh:** Every device connects directly to every other device.
* **Partial mesh:** Only selected devices have multiple direct connections.

### Point-to-Point Topology

* A direct connection between two devices.
* Common in WAN links and router-to-router connections.

### Point-to-Multipoint Topology

* One central device connects to multiple remote devices.
* Common in wireless networks and certain WAN technologies.

## 3\. Three-Tier Network Architecture

A hierarchical network design that divides the network into three layers.

### Access Layer

* Connects end devices to the network.
* Provides user and device connectivity.
* Commonly consists of access switches.

### Distribution Layer

* Connects multiple access-layer switches.
* Handles routing, policy enforcement, and traffic filtering.
* Acts as a boundary between the access and core layers.

### Core Layer

* Provides fast and reliable connectivity between distribution layers.
* Focuses on high-speed forwarding and availability.
* Designed to minimize unnecessary processing.

## 4\. Spine-Leaf Architecture

A modern network architecture commonly used in data centers.

* **Spine switches:** Form the backbone of the architecture.
* **Leaf switches:** Connect servers and other end devices to the network.
* Every leaf switch connects to every spine switch.
* Provides predictable connectivity and supports horizontal scaling.



