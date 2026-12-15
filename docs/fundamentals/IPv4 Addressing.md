# IPv4 Addressing

## 1\. Introduction

An **IP address (Internet Protocol address)** is a logical address assigned to a network interface. It operates at **Layer 3 (Network Layer)** of the OSI model.

IPv4 uses a **32-bit address**, divided into four 8-bit sections called octets.

Example:

`192.168.1.10`

* 32 bits in total.
* 4 octets.
* 8 bits per octet.
* Each octet is represented as a decimal number from 0 to 255.

### IPv4 Address Structure

An IPv4 address consists of two logical portions:

* **Network Portion:** Identifies the network.
* **Host Portion:** Identifies a device within that network.

The subnet mask determines which bits belong to the network and host portions.

## 2\. Number Systems

### Binary (Base 2)

Binary uses only two digits:

`0, 1`

Each binary position represents a power of 2.

|Position|128|64|32|16|8|4|2|1|
|-|-:|-:|-:|-:|-:|-:|-:|-:|
|Power|2⁷|2⁶|2⁵|2⁴|2³|2²|2¹|2⁰|

Example:

`11000000`

= 128 + 64

= **192**

### Decimal (Base 10)

Decimal uses ten digits:

`0, 1, 2, 3, 4, 5, 6, 7, 8, 9`

Each position represents a power of 10.

### Binary to Decimal Example

`10101100`

= 128 + 0 + 32 + 0 + 8 + 4 + 0 + 0

= **172**

### Important Values

* Minimum value of an octet: 0 (`00000000`)
* Maximum value of an octet: 255 (`11111111`)
* Total possible values: 256

## 3\. Classful IPv4 Addressing

Classful addressing is an older IPv4 addressing system that divides addresses into five classes based on their leading bits.

|Class|First Octet Range|Default Mask|Purpose|
|-|-|-|-|
|A|1–126|255.0.0.0 (/8)|Large networks|
|B|128–191|255.255.0.0 (/16)|Medium networks|
|C|192–223|255.255.255.0 (/24)|Small networks|
|D|224–239|N/A|Multicast|
|E|240–255|N/A|Experimental / Reserved|

### Class A, B, and C Structure

**Class A**

`N . H . H . H`

* 1 octet for network portion.
* 3 octets for host portion.
* Default prefix: /8.

**Class B**

`N . N . H . H`

* 2 octets for network portion.
* 2 octets for host portion.
* Default prefix: /16.

**Class C**

`N . N . N . H`

* 3 octets for network portion.
* 1 octet for host portion.
* Default prefix: /24.

### Special Address Ranges

* `0.0.0.0/8`: Current network / special-purpose addresses.
* `127.0.0.0/8`: Loopback range.
* `224.0.0.0/4`: Multicast range.
* `240.0.0.0/4`: Reserved for future or experimental use.

**Important:**

* Class A's first-octet range is 0–127, but traditional usable Class A network numbers are 1–126.
* `127.0.0.1` is a commonly used loopback address.
* `255.255.255.255` is the limited broadcast address.

## 4\. Network Address and Broadcast Address

In traditional classful addressing, the network and host portions are determined by the default class mask.

For a conventional IPv4 subnet:

### Network Address

The network address identifies the subnet.

* All host bits are set to `0`.
* It cannot normally be assigned to an individual host.

### Broadcast Address

The broadcast address sends traffic to all hosts on the local subnet.

* All host bits are set to `1`.
* It cannot normally be assigned to an individual host.

### Example: Class C Network

Network: `192.168.1.0/24`

|Address Type|IP Address|
|-|-|
|Network Address|192.168.1.0|
|First Usable Host|192.168.1.1|
|Last Usable Host|192.168.1.254|
|Broadcast Address|192.168.1.255|

**Note:** The `.0` and `.255` rule applies to this particular /24 subnet, not every IPv4 network. With CIDR subnetting, network and broadcast addresses depend on the subnet mask.

## 5\. Usable Host Calculation

For a conventional IPv4 subnet:

**Usable Hosts = 2ⁿ − 2**

Where `n` is the number of host bits.

We subtract 2 because:

* One address represents the network.
* One address represents the broadcast.

### Examples

|Prefix|Host Bits|Total Addresses|Usable Hosts|
|-|-:|-:|-:|
|/8|24|16,777,216|16,777,214|
|/16|16|65,536|65,534|
|/24|8|256|254|
|/25|7|128|126|
|/26|6|64|62|
|/27|5|32|30|
|/28|4|16|14|
|/29|3|8|6|
|/30|2|4|2|

**Exception:** Special subnet sizes such as /31 point-to-point links and /32 host routes have different usage rules.



## 6\. Number of Classful Networks

The number of possible networks in each class depends on the number of bits available for the network ID.

### Formula

**Number of Networks = 2ⁿ**

Where:

* `n` = Number of network bits available for identifying networks.
* Exclude the fixed leading bits used to identify the address class.

|Class|Network Bits|Fixed Class Bits|Calculation|Networks|
|-|-:|-:|-|-:|
|A|8|1|2⁷|128 (126 usable)|
|B|16|2|2¹⁴|16,384|
|C|24|3|2²¹|2,097,152|

### Example: Class C

Class C uses the first 3 octets for the network portion.

* Network bits = 3 × 8 = 24 bits.
* Fixed leading bits = `110` (3 bits).
* Available network bits = 24 − 3 = 21 bits.

Therefore:

`2²¹ = 2,097,152 networks`

**Note:** Class A has 128 theoretical network numbers, but network numbers 0 and 127 are reserved, leaving 126 traditionally usable Class A networks.

\---

## 7\. Private IPv4 Addresses

Private IP addresses are reserved for internal networks, such as home, office, and enterprise LANs.

They are not directly routable across the public Internet.

### RFC 1918 Private Address Ranges

|Class|Private IP Range|CIDR|Number of Classful Networks|
|-|-|-|-:|
|A|10.0.0.0 – 10.255.255.255|/8|1|
|B|172.16.0.0 – 172.31.255.255|/12|16|
|C|192.168.0.0 – 192.168.255.255|/16|256|

### Important Notes

* Class A private range: One traditional Class A network.
* Class B private range: Sixteen traditional Class B networks.
* Class C private range: 256 traditional Class C networks.

The ranges above are reserved private blocks. CIDR allows them to be subnetted into smaller networks.

**Example:**

A home router might use:

`192.168.1.0/24`

* Network address: `192.168.1.0`
* Usable host range: `192.168.1.1 – 192.168.1.254`
* Broadcast address: `192.168.1.255`

\---

## 8\. NAT (Network Address Translation)

NAT translates IP addresses between private and public networks.

It is commonly configured on routers or firewalls to allow devices using private IP addresses to communicate with the Internet.

### Why Do We Need NAT?

* Private IP addresses cannot be routed across the public Internet.
* Public IP addresses are limited.
* Multiple internal devices can share a public IPv4 address through NAT, commonly using PAT (Port Address Translation).

### Basic NAT Communication

```text
Private LAN                  Router                  Internet
192.168.1.10  ---------->  \\\[NAT / PAT]  ---------->  Public Network
192.168.1.11  ---------->  \\\[Translation]
192.168.1.12  ---------->  \\\[Translation]
```

The router translates private source addresses into a public address when traffic leaves the network.

**Important:** NAT and routing are different functions. Routing forwards packets between networks; NAT modifies IP address information.

\---

## 9\. Special IPv4 Addresses

|Address / Range|Purpose|
|-|-|
|`0.0.0.0`|Unspecified address; also used to represent a default route in routing tables|
|`255.255.255.255`|Limited broadcast address|
|`127.0.0.1`|Common IPv4 loopback address (localhost)|
|`127.0.0.0/8`|Entire IPv4 loopback range|
|`169.254.0.0/16`|IPv4 link-local address range (APIPA)|

### APIPA (Automatic Private IP Addressing)

When a DHCP client cannot obtain an IPv4 address, it may automatically assign itself an address from:

`169.254.0.0/16`

Example:

`169.254.10.25`

Important points:

* Commonly used by Windows devices.
* Allows communication with other devices on the same link-local network.
* Does not normally provide Internet connectivity.
* Indicates that DHCP configuration may have failed.

\---

## 10\. IP Addressing and Network Troubleshooting Commands

### Windows Commands

|Command|Purpose|
|-|-|
|`ipconfig`|Displays basic IP configuration|
|`ipconfig /all`|Displays detailed network configuration|
|`ping 192.168.1.1`|Tests connectivity to a destination|
|`nslookup google.com`|Queries DNS to resolve a domain name|
|`tracert google.com`|Displays the route toward a destination|

### Linux / macOS Commands

|Command|Purpose|
|-|-|
|`ip addr show`|Displays network interfaces and IP addresses|
|`ifconfig`|Displays or configures network interfaces (legacy on many systems)|
|`ping -c 4 192.168.1.1`|Sends 4 ICMP echo requests|
|`traceroute google.com`|Displays the route toward a destination|
|`dig cisco.com`|Queries DNS records|

### Command Examples

**Windows**

```powershell
ipconfig /all
ping 8.8.8.8
nslookup google.com
tracert google.com
```

**Linux / macOS**

```bash
ip addr show
ping -c 4 8.8.8.8
traceroute google.com
dig cisco.com
```

**Note:** `ping -c 4` sends four packets on Linux/macOS. Windows uses `ping -n 4` for the same purpose.

