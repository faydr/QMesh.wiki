# Overview
QMesh's system consists of two key components: the low-level MAC layer, and the high-level application layer (APP). The MAC layer roughly corresponds to the physical and link layers in the OSI network model, while the APP layer corresponds to the higher layers (network, application, etc.). 

A minimum implementation of QMesh comprises a device that implements the QMesh-MAC. Typically, these devices serve as standalone repeaters, although they can also interface with other devices over a relatively low-speed byte interface such as a UART.

# Hardware Architecture
## QMesh-MAC
QMesh-MAC hardware consists of a LoRa radio (Semtech SX127x, SX126x) interfacing with a high-performance microcontroller over the radio's SPI interface. The microcontroller should be high enough performance to be able to receive QMesh frames, check their validity, and retransmit them at the right time. Ideally, the microcontroller should be fast enough to perform forward error correction encoding and decoding within the time constraints of the QMesh-MAC protocol. As an example, the current development examples of QMesh use at least an ARM Cortex-M4 at 80MHz.

## QMesh-APP


# Software Architecture
## QMesh-MAC

## QMesh-APP