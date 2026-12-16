# IPv4 Subnetting Basics



## 1\. Classful vs Classless Addressing

### Classful Addressing

Uses fixed default subnet masks based on the IPv4 address class.

|Class|Default Prefix|Default Subnet Mask|
|-|-:|-|
|A|/8|255.0.0.0|
|B|/16|255.255.0.0|
|C|/24|255.255.255.0|

### Classless Addressing (CIDR)

Uses variable-length prefixes instead of fixed class-based masks.

Examples:

|Prefix|Subnet Mask|
|-|-|
|/9|255.128.0.0|
|/22|255.255.252.0|
|/28|255.255.255.240|

\---

## 2\. Subnetting Example

**Given:** `172.16.1.0/18`

### Step 1 — Identify the Original Class

* First octet: `172`
* Class: B
* Default prefix: `/16`

### Step 2 — Identify the New Prefix

* Original prefix: `/16`
* New prefix: `/18`

### Step 3 — Calculate the New Subnet Mask

`/18` in binary:

`11111111.11111111.11000000.00000000`

Decimal:

`255.255.192.0`

### Step 4 — Calculate Borrowed Bits

Borrowed bits = New prefix − Original prefix

`18 − 16 = 2 bits`

### Step 5 — Calculate Remaining Host Bits

Host bits = 32 − New prefix

`32 − 18 = 14 bits`

### Step 6 — Calculate Subnetting Information

|Calculation|Formula|Result|
|-|-|-:|
|Number of subnets|2^N = 2^2|4|
|Usable hosts per subnet|2^H − 2 = 2^14 − 2|16,382|
|Block size|256 − 192|64|

Where:

* N = borrowed bits (2)
* H = remaining host bits (14)

**Block size:** 64 in the third octet.

\---

## 3\. Identify the Subnet Ranges

Because the block size is 64 in the third octet, subnet addresses increase by 64:

`0 → 64 → 128 → 192`

|Subnet|Network Address|First Usable IP|Last Usable IP|Broadcast Address|
|-|-|-|-|-|
|1|172.16.0.0|172.16.0.1|172.16.63.254|172.16.63.255|
|2|172.16.64.0|172.16.64.1|172.16.127.254|172.16.127.255|
|3|172.16.128.0|172.16.128.1|172.16.191.254|172.16.191.255|
|4|172.16.192.0|172.16.192.1|172.16.255.254|172.16.255.255|

### Important Rules

* Network address: All host bits are `0`.
* Broadcast address: All host bits are `1`.
* First usable IP: Network address + 1.
* Last usable IP: Broadcast address − 1.
* Next network address: Current network address + block size (in the interesting octet).

**Example:**

`172.16.0.0/18`

* Network: `172.16.0.0`
* First usable: `172.16.0.1`
* Last usable: `172.16.63.254`
* Broadcast: `172.16.63.255`

