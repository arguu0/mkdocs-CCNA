# Network Transmission Media

## 1\. Guided vs. Unguided Media

* **Guided media:** Transmits data through a physical medium, such as copper or fiber-optic cables.
* **Unguided media:** Transmits data wirelessly through electromagnetic waves, such as radio waves.

## 2\. Copper Cables

Copper cables transmit data using electrical signals.

### Coaxial Cable

A cable consisting of a central copper conductor, insulation, metallic shielding, and an outer protective jacket.

**Characteristics:**

* Provides shielding against external interference.
* Commonly used in cable television, broadband Internet, and CCTV.
* Uses connectors such as BNC and F-type, depending on the application.

**Common Cable Types:**

|Type|Common Applications|
|-|-|
|RG-6|Cable TV and satellite connections|
|RG-58|Legacy 10BASE2 Ethernet|
|RG-59|CCTV and video transmission|
|RG-11|Longer cable runs in TV and broadband systems|
|RG-8|Legacy 10BASE5 Ethernet|

### Twisted-Pair Cable

Consists of pairs of insulated copper wires twisted together to reduce electromagnetic interference and crosstalk.

**Types:**

* **UTP (Unshielded Twisted Pair):** No additional overall shielding; commonly used in Ethernet LANs.
* **STP (Shielded Twisted Pair):** Includes shielding to reduce electromagnetic interference.

### Ethernet Cable Categories

|Category|Common Capability|
|-|-|
|Cat5|Historically used for Fast Ethernet|
|Cat5e|Gigabit Ethernet up to 100 meters|
|Cat6|Gigabit Ethernet up to 100 meters; 10 Gbps up to 55 meters under specified conditions|
|Cat6A|10 Gigabit Ethernet up to 100 meters|

Actual performance depends on installation conditions and applicable standards.

## 3\. Fiber-Optic Cable

Fiber-optic cables transmit data using light signals through glass or plastic fibers.

**Advantages:**

* High bandwidth capacity.
* Supports long-distance communication.
* Immune to electromagnetic interference.
* Provides electrical isolation.

### Single-Mode Fiber (SMF)

* Uses a very small core.
* Transmits light primarily along a single propagation mode.
* Suitable for long-distance communication.
* Commonly used by ISPs and telecommunications providers.

### Multimode Fiber (MMF)

* Uses a larger core.
* Supports multiple light propagation modes.
* Commonly used for shorter-distance connections.
* Often used in data centers and enterprise networks.

### Common Fiber Connectors

|Connector|Characteristics|
|-|-|
|LC|Small form factor; commonly used in modern network equipment|
|SC|Push-pull connector|
|FC|Threaded connector|

## 4\. Wireless Media

Wireless communication transmits data using electromagnetic waves without physical cables.

### Radio Frequency (RF)

* Uses radio waves to transmit information.
* Used in Wi-Fi, Bluetooth, cellular networks, and other wireless technologies.

### Wi-Fi

* A wireless networking technology based on IEEE 802.11 standards.
* Allows devices to connect to a local network without Ethernet cables.
* Commonly operates in 2.4 GHz, 5 GHz, and 6 GHz frequency bands, depending on the Wi-Fi standard and equipment.

## 5\. Ethernet Cable Standards

### RJ45 Connector

* Commonly used with twisted-pair Ethernet cables.
* Uses eight electrical contacts.
* More precisely, the common connector is an 8P8C modular connector.

### T568A and T568B

Two wiring standards that define the arrangement of wire colors in an Ethernet cable connector.

|Pin|T568A|T568B|
|-|-|-|
|1|White/Green|White/Orange|
|2|Green|Orange|
|3|White/Orange|White/Green|
|4|Blue|Blue|
|5|White/Blue|White/Blue|
|6|Orange|Green|
|7|White/Brown|White/Brown|
|8|Brown|Brown|

### Straight-Through Cable

* Uses the same wiring standard on both ends.
* T568A to T568A or T568B to T568B.
* Traditionally used to connect different types of Ethernet devices.

### Crossover Cable

* Uses T568A on one end and T568B on the other.
* Traditionally used to connect similar Ethernet devices.
* Modern devices often support Auto-MDIX, which can automatically adjust transmit and receive pairs.

### Auto-MDIX

* Automatically detects and adjusts the transmit and receive pairs on an Ethernet interface.
* Allows devices to use either straight-through or crossover cables.

## 6\. Power over Ethernet (PoE)

PoE allows electrical power and network data to travel through the same Ethernet cable.

**Common PoE Standards:**

|Standard|Maximum Power from PSE|
|-|-:|
|IEEE 802.3af (PoE)|15.4 W|
|IEEE 802.3at (PoE+)|30 W|
|IEEE 802.3bt (PoE++ Type 3)|60 W|
|IEEE 802.3bt (PoE++ Type 4)|90 W|

**PSE (Power Sourcing Equipment):** Supplies power, such as a PoE switch or injector.

**PD (Powered Device):** Receives power, such as an IP phone, wireless access point, or IP camera.

