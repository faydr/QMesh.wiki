# Overview
QMesh's system consists of two key components: the low-level MAC layer, and the high-level application layer (APP). The MAC layer roughly corresponds to the physical and link layers in the OSI network model, while the APP layer corresponds to the higher layers (network, application, etc.). 

A minimum implementation of QMesh comprises a device that implements the QMesh-MAC. Typically, these devices serve as standalone repeaters, although they can also interface with other devices over a relatively low-speed byte interface such as a UART.

# Hardware Architecture
QMesh's hardware architecture partitions the QMesh system into the QMesh-MAC and QMesh-APP components. Using separate hardware components allows for modular development and debugging of two components with fairly distinct hardware needs, which are discussed hereafter.

## QMesh-MAC

![QMesh Standalone Node](https://faydrus.files.wordpress.com/2019/07/standalone-node-e1563542581368.png)

QMesh-MAC hardware consists of a LoRa radio (Semtech SX127x, SX126x) interfacing with a high-performance microcontroller over the radio's SPI interface. The microcontroller should be high enough performance to be able to receive QMesh frames, check their validity, and retransmit them at the right time. Ideally, the microcontroller should be fast enough to perform forward error correction encoding and decoding within the time constraints of the QMesh-MAC protocol. As an example, the current development examples of QMesh use at least an ARM Cortex-M4 at 80MHz.

Low-latency access to the SPI interface is essential due to the synchronized nature of the QMesh-MAC protocol. As a result, a microcontroller running either bare metal or an RTOS or an FPGA is necessary. A Linux SBC like a Raspberry Pi is unlikely to work properly, and a USB->SPI interface to a LoRa modem is most likely a complete nonstarter due to USB's _very_ high latency (on the order of 10s of ms).

## QMesh-APP

![QMesh Node with APP Support](https://faydrus.files.wordpress.com/2019/07/client-node-esp32-cropped-1.png)

*NOTE:* _QMesh-APP is currently less well-defined than QMESH-MAC._ In general, QMesh-APP is expected to be more user-facing, and can include a bunch of different possible applications such as: test/chat, push-to-talk (PTT) voice, and/or telemetry.

In general, these applications have less "bare metal" requirements than QMesh-MAC does. Generally, the hardware will need to support a UI for texting, audio input/output for voice communications, and/or a GPS receiver or other sensors for telemetry. For early PoC's, this will probably be a PC interfacing with a QMesh-MAC device over a USB->UART cable. More advanced designs will try to use a smartphone for these features, given that a smartphone provides a compact, energy-efficient GUI with audio and video interfacing and a GPS receiver. To enable the phone to interface with a QMesh device, there will need to be some sort of wireless interface between QMesh and the smartphone, such as Wi-Fi or BLE using an ESP32/ESP8266.

# Software Architecture
## QMesh-MAC
![Software architecture for the standalone node.](https://faydrus.files.wordpress.com/2019/07/sw-client-node-standalone-e1563542809731.png)

![Packet Processing FSM.](https://faydrus.files.wordpress.com/2019/07/packet-processing-fsm-1-e1564365211484.png)

## QMesh-APP
![Software architecture for the full client node.](https://faydrus.files.wordpress.com/2019/07/sw-client-node-esp32.png)