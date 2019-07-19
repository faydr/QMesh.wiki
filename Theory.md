# Mesh Network
Mesh networks are networks that cooperatively transfer between nodes in a non-hierarchical manner. By connecting to as many nodes as possible, they can provide redundancy against unreliable links. They are commonly used with wireless networks, where interference and fading can make connections unreliable.

![Diagram of a mesh network](https://e2e.ti.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-08-84/Mesh_2500_20graphicB_5F00_W.jpg) [Source of Diagram](https://e2e.ti.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-08-84/Mesh_2500_20graphicB_5F00_W.jpg)

## Synchronized Mesh Network
A synchronized mesh network is where mesh nodes communicate in a time-synchronized manner. Such time synchronization facilitates time-division channel access methods such as Time-Division Multiple Access (TDMA).

## Flooding
There exist two major types of methods for conveying data across a mesh network: _routing_ and _flooding_. Routed networks carry data over a specific route between nodes, while flooding sends data to every node in the mesh network. While routing is more efficient and minimizes unnecessary communication, it suffers from several drawbacks:
1. **Need for route discovery.** Nodes need to be aware of their neighbors so that they can build routes. Doing so requires that the nodes periodically communicate with each other. Dynamically changing network environments (nodes coming on and offline, moving around, etc.) makes neighbor discovery and building new routes even more challenging.
2. **Multi-Hop Routing.** Multi-hop routes can become quite complicated, especially as the number of hops exceeds 6.
3. **Self-healing.** Self-healing is more challenging with routed networks, as new routes need to be developed as nodes enter and exit and move around.
4. **Hidden stations.** When wireless nodes have different RF communications capabilities, such as differing transmit power levels, a hidden station scenario may occur where low power nodes may be able to hear high power nodes, but high power nodes cannot hear them. While such a scenario precludes two-way communication, there are use cases where one-way communications with the low-power nodes would still be useful.

Another advantage that flooding provides versus many types of routing is spatial diversity. Transmitting the same data via multiple nodes gives a receiving station multiple opportunities to receive the same data. Such diversity can allow the receiving station to successfully receive the signal in spite of e.g. interference and multipath fading.

## Synchronized Flooding
Synchronized flooding causes the retransmission events to occur at preceisely-timed intervals. A key benefit of synchronized flooding is that the highly controlled retransmission intervals make it straightforward to implement streaming data, which in QMesh will be ultimately leveraged for carrying voice. Synchronized flooding was originally implemented in Glossy[2] for use in Wireless Sensor Networks. Synchronized flooding also forms the basis for Trellisware's Barrage Relay Networks[3], which can convey telemetry, voice, and data.

## Broadcast Storm Problem
A major potential issue with flooding, and especially synchronized flooding where multiple nodes retransmit at the same time, is large-scale collisions. Large numbers of collisions can cause the performance of the network to drop considerably, as transmission failures cause data communications to be retransmitted, and the communication medium becomes useless. The following sections discuss the different methods used by QMesh to mitigate these destructive collisions and thus avoid the broadcast storm problem.

# The QMesh Approach
QMesh can utilize one or more techniques to allow for successful reception of one of the simultaneously-transmitted packets. Different techniques can be combined to improve collision receiption, depending on the needs of different scenarios (spectrum availability, node density, etc.).

## LoRa
LoRa is Semtech's proprietary implementation of Chirp Spread Spectrum (CSS), designed to be used for ultra-low-power, low-bitrate IoT applications. It is the underlying waveform used by the LoRaWAN Low-Power Wide-Area Network (LPWAN) protocol. LoRa provides several key advantages over other, commonly-used modulations, such as FSK:
1. **Higher receive sensitivity.** LoRa can provide 8dB (or more) receive sensitivity versus FSK.
2. **Improved resistance to multipath fading.** The wide modulated bandwidth, along with support for per-symbol frequency hopping, provides this capability.
3. **Orthogonality.** Different spreading factors are somewhat orthogonal to each other. Moreover, it is possible to swap the I and Q samples in the LoRa modem to reverse the chirp polarity. Doing so provides further orthogonality. These orthogonal modulations can be utilized to allow independent communications to occur at the same time and on the same RF channel.
4. **Interference resistance.** LoRa, like other spread spectrum modulation techniques, resists narrowband interference, which appears as noise to the receiver.
5. **Constant envelope.** Like FSK and PSK, LoRa is constant envelope. This allows it to be used with the same ow-cost amplifiers used with FM, DMR, P25, etc. Constant envelope modulations also enjoy the FM capture effect, where the receiver will automatically receive one of two identical, colliding signals if one signal is at least 6dB stronger than the other one.

## Per-Symbol Offsets
Adding a small offset (i.e., an offset of less than one LoRa symbol period) helps reduce the likelihood of destructive collisions. This technique was demonstrated in [1].

## Controlled Adding of Frequency Error
Since LoRa has a high tolerance (up to 20%-25% of the modulated bandwidth) for frequency error, it is possible to add controlled amounts of frequency error to transmissions to spread out different transmissions in order to reduce interference between concurrent transmissions.

## Orthogonal Frequency Hopping
LoRa supports per-symbol frequency hopping, mainly to meet regulatory requirements for frequency hopping and dwell time. QMesh leverages this frequency hopping to allow for concurrent transmissions, at a given time, to exist on completely-different frequencies. Through careful frequency selection and offsetting transmissions by multiples of the symbol time, QMesh reduces the likelihood that concurrent transmissions will collide on identical frequencies.

## Slotted ALOHA Preambles

![Slotted ALOHA preambles.](https://faydrus.files.wordpress.com/2019/07/slotted-aloha-preambles-e1563561795759.png)

While LoRa supports frequency hopping on the data symbols, the preamble must stay on the first frequency. As a result, the preambles can still collide. To reduce the likelihood of these collisions, QMesh supports a slotted ALOHA mechanism for offsetting the preambes within a given time slot.

## Improved Forward Error Correction
LoRa includes a basic Forward Error Correction (FEC) in the form of a Hamming code. QMesh leverages relatively-powerful 32-bit microcontrollers to implement more advanced FEC. 
More advanced FEC algorithms allow for:
* Better receive performance (up to 6-7dB, and up to 3-4dB at an identical bitrate).
* Better resistance to slow fading
* Better resistance to interference (such as from other colliding packets)
Current implementations use either a convolutional code (a.k.a. a "Viterbi" code) or a Reed-Solomon-Viterbi (RSV) code. These codes come from Brian Armstrong's `libcorrect` library[4]. These codes have been successfully used in Wi-Fi, and various NASA spacecraft. Future versions of QMesh may use more advanced Low Density Parity Check (LDPC) codes, which J.P. Norair and Patrick Burns have demonstrated to produce major improvements in LoRa communication performance[5].