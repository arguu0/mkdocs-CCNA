# Layer 2 Switching

**Date:** 22 December 2026

## 1\. Ethernet Cable Types

Traditional Ethernet cabling rules:

|Connection|Cable Type|
|-|-|
|Router ↔ Switch|Straight-through|
|PC ↔ Switch|Straight-through|
|Switch ↔ Switch|Crossover|
|Router ↔ Router|Crossover|
|PC ↔ PC|Crossover|



**Exception:** Router ↔ PC uses Crossover even though different device type.

**Important:** Modern devices commonly support Auto-MDIX, which automatically detects and adjusts for the cable type. Therefore, crossover cables are less commonly needed.

## 2\. Switch Types

### Modular Switch

* Supports additional modules or line cards.
* Can expand port capacity or add other hardware capabilities.
* Common in enterprise networks.

### Fixed-Configuration Switch

* Has a fixed set of ports.
* Generally cannot accept additional line cards.
* Some models still support optional uplink modules.

### Managed Switch

* Can be configured and monitored.
* Supports features such as VLANs, STP and port security.

### Unmanaged Switch

* Plug-and-play.
* No user-configurable management interface.
* Uses default behavior and settings.

### Enterprise vs SOHO Devices

* Enterprise: Designed for larger networks, with more advanced features and management capabilities.
* SOHO (Small Office/Home Office): Designed for smaller networks, usually simpler and easier to deploy.

## 3\. Switch and Router Ports

### Access Port

* Connects end devices such as PCs, printers and IP phones.
* Typically carries traffic for one VLAN.

### Uplink Port

* Connects network devices, such as switches, routers and access points.
* May operate at higher speeds (e.g. 1 Gbps, 10 Gbps or more).
* Can carry multiple VLANs when configured as a trunk.

### Management Port

* Dedicated Ethernet interface for device management.
* Often used for out-of-band management through a separate management network.
* Not normally used to connect customer/end-user devices.

### Console Port

* Provides local access to the device CLI.
* Used for initial configuration and troubleshooting.
* Common interfaces include RJ45 (8P8C) and USB console.
* May connect to a computer through a USB console cable or a serial adapter.

### AUX Port

* Auxiliary port historically used for remote device management through a modem and telephone line.
* Rarely used in modern networks.

