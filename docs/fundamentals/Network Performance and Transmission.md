# Network Performance and Transmission

## 1\. Bandwidth

Bandwidth is the maximum theoretical data-carrying capacity of a network connection.

* Measured in bits per second (bps).
* Common units include Kbps, Mbps, and Gbps.
* Represents the capacity of a connection, not necessarily the actual transfer rate.

Example:

A 1 Gbps Ethernet link has a theoretical link rate of 1 billion bits per second.

## 2\. Throughput

Throughput is the actual amount of data successfully transferred over a network in a given period.

* Usually measured in bits per second.
* Affected by congestion, protocol overhead, errors, and network conditions.
* Usually lower than the available bandwidth.

## 3\. Goodput

Goodput is the amount of useful application data successfully delivered per second.

* Excludes protocol overhead and retransmitted data.
* Represents the useful data received by the application.

**Relationship:**

Bandwidth = Maximum theoretical capacity

Throughput = Actual data transfer rate

Goodput = Useful application data transfer rate

## 4\. Latency

Latency is the time it takes for data to travel from a source to a destination.

* Usually measured in milliseconds (ms).
* Affected by propagation distance, processing, queuing, and transmission delays.
* Lower latency is generally better for real-time applications.

## 5\. Jitter

Jitter is the variation in packet delay over time.

* High jitter causes inconsistent packet arrival times.
* Can negatively affect voice and video communication.
* Often managed using Quality of Service (QoS).

## 6\. Packet Loss

Packet loss occurs when transmitted packets fail to reach their destination.

Common causes:

* Network congestion.
* Faulty cables or interfaces.
* Wireless interference.
* Hardware problems.
* Configuration issues.

Effects:

* Retransmissions in TCP.
* Reduced application performance.
* Audio and video interruptions.

## 7\. Bits vs. Bytes

* **Bit (b):** The smallest unit of digital data, represented as 0 or 1.
* **Byte (B):** A group of 8 bits.

Common notation:

* Mbps = Megabits per second.
* MB/s = Megabytes per second.
* Gbps = Gigabits per second.
* GB = Gigabytes.

Example:

100 Mbps ÷ 8 = 12.5 MB/s

This is a theoretical conversion before accounting for protocol overhead and other limitations.

## 8\. Transmission Speed and Data Rate

Network data rates are commonly measured in bits per second.

|Unit|Equivalent|
|-|-|
|1 Kbps|1,000 bps|
|1 Mbps|1,000,000 bps|
|1 Gbps|1,000,000,000 bps|
|1 Tbps|1,000,000,000,000 bps|

**Note:** Networking commonly uses decimal SI prefixes for data rates.

## 9\. Signal Attenuation

Attenuation is the reduction in signal strength as it travels through a transmission medium.

Causes:

* Cable length.
* Resistance and material properties.
* Signal frequency.
* Connector and cable losses.

Possible solutions:

* Use appropriate cable types.
* Reduce cable length.
* Use repeaters or regenerators where appropriate.
* Use fiber-optic connections for longer distances.

## 10\. Electromagnetic Interference (EMI)

EMI is unwanted electromagnetic energy that disrupts signal transmission.

Common sources:

* Electric motors.
* Power cables.
* Fluorescent lighting.
* Radio transmitters.
* Electrical equipment.

Ways to reduce EMI:

* Use shielded cables where appropriate.
* Maintain proper cable separation.
* Use fiber-optic cables in environments with significant electromagnetic interference.

## 11\. Crosstalk

Crosstalk occurs when a signal from one communication channel interferes with another channel.

In twisted-pair cables, electrical signals in one pair can affect neighboring pairs.

Ways to reduce crosstalk:

* Properly twisted cable pairs.
* Use cables that meet the required category specifications.
* Avoid excessive untwisting during cable termination.

## 12\. Signal-to-Noise Ratio (SNR)

SNR compares the strength of the desired signal with the background noise.

* A higher SNR generally indicates a clearer signal.
* A lower SNR means noise has a greater impact on communication.
* Commonly measured in decibels (dB).

**Formula:**

SNR (dB) = 10 log10 (Signal Power / Noise Power)

