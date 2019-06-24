# Mesh Network

## Synchronized Mesh Network

## Flooding

## Synchronized Flooding

## Broadcast Storm Problem

# The QMesh Approach

## LoRa

## Per-Symbol Offsets

## Controlled Adding of Frequency Error

## Orthogonal Frequency Hopping

## Slotted ALOHA Preambles

## Improved Forward Error Correction
LoRa includes a basic Forward Error Correction (FEC) in the form of a Hamming code. QMesh leverages relatively-powerful 32-bit microcontrollers to implement more advanced FEC. 
More advanced FEC algorithms allow for:
* Better receive performance (up to 6-7dB, and up to 3-4dB at an identical bitrate).
* Better resistance to slow fading
* Better resistance to interference (such as from other colliding packets)
Current implementations use either a convolutional code (a.k.a. a "Viterbi" code) or a Reed-Solomon-Viterbi (RSV) code. These codes have been successfully used in Wi-Fi, and various NASA spacecraft. Future versions of QMesh may use more advanced Low Density Parity Check (LDPC) codes.