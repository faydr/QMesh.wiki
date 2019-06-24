# Mesh Network

## Synchronized Mesh Network

## Flooding

## Synchronized Flooding

## Broadcast Storm Problem

# The QMesh Approach

## LoRa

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