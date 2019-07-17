# Mesh Network
Mesh networks are networks that cooperatively transfer between nodes in a non-hierarchical manner. By connecting to as many nodes as possible, they can provide redundancy against unreliable links. They are commonly used with wireless networks, where interference and fading can make connections unreliable.

![Diagram of a mesh network.](https://e2e.ti.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-08-84/Mesh_2500_20graphicB_5F00_W.jpg). Source: [Source of Diagram](https://e2e.ti.com/cfs-file/__key/communityserver-blogs-components-weblogfiles/00-00-00-08-84/Mesh_2500_20graphicB_5F00_W.jpg)

## Synchronized Mesh Network
A synchronized mesh network is where mesh nodes communicate in a time-synchronized manner. Such time synchronization facilitates time-division channel access methods such as Time-Division Multiple Access (TDMA).

## Flooding

## Synchronized Flooding

## Broadcast Storm Problem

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

## Controlled Adding of Frequency Error
Since LoRa has a high tolerance (up to 20%-25% of the modulated bandwidth) for frequency error, it is possible to add controlled amounts of frequency error to transmissions to spread out different transmissions in order to reduce interference between concurrent transmissions.

## Orthogonal Frequency Hopping
LoRa supports per-symbol frequency hopping, mainly to meet regulatory requirements for frequency hopping and dwell time. QMesh leverages this frequency hopping to allow for concurrent transmissions, at a given time, to exist on completely-different frequencies. Through careful frequency selection and offsetting transmissions by multiples of the symbol time, QMesh reduces the likelihood that concurrent transmissions will collide on identical frequencies.

## Slotted ALOHA Preambles
While LoRa supports frequency hopping on the data symbols, the preamble must stay on the first frequency. As a result, the preambles can still collide. To reduce the likelihood of these collisions, QMesh supports a slotted ALOHA mechanism for offsetting the preambes within a given time slot.

## Improved Forward Error Correction
LoRa includes a basic Forward Error Correction (FEC) in the form of a Hamming code. QMesh leverages relatively-powerful 32-bit microcontrollers to implement more advanced FEC. 
More advanced FEC algorithms allow for:
* Better receive performance (up to 6-7dB, and up to 3-4dB at an identical bitrate).
* Better resistance to slow fading
* Better resistance to interference (such as from other colliding packets)
Current implementations use either a convolutional code (a.k.a. a "Viterbi" code) or a Reed-Solomon-Viterbi (RSV) code. These codes have been successfully used in Wi-Fi, and various NASA spacecraft. Future versions of QMesh may use more advanced Low Density Parity Check (LDPC) codes.