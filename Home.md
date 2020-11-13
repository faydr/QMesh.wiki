# Welcome to the QMesh wiki!

QMesh is a novel mesh networking protocol designed to provide rapid self-healing and streaming capabilities to mesh networks in order to allow for voice communications. QMesh applies two techniques to the LoRa Chirp Spread Spectrum (CSS) waveform in order to make QMesh work: Coded Chirp Spread Spectrum (CCSS) and Chirp Offset Multiple Access (COMA).

## Coded Chirp Spread Spectrum (CCSS)
Forward Error Correction (FEC) is essential to getting reliable communications in the presence of the large amount of self-interference that occurs with synchronized flooding. As a result, QMesh implements a sophisticated form of FEC on top of LoRa, currently Reed-Solomon-Viterbi (RSV). RSV is a combination of convolutional coding concatenated with Reed-Solomon coding. Used in the past in such applications as interplanetary spacecraft, RSV increases communication reliability for both weak signals as well as against interference. 

## Chirp Offset Multiple Access (COMA)


### Documents:
* [Coding Gains using Convolutional Codes ](http://www.eecs.umich.edu/courses/eecs555/chap9.pdf)
* [Haystack presentation about using LDPC with LoRa](https://medium.com/@patburns/announcing-haystack-xr-mode-for-lora-fbf667164933)
* [Libcorrect (easy-to-use implementation of Reed-Solomon and convolutional codes](https://github.com/quiet/libcorrect)

## Hardware
QMesh uses fairly high-end STM32 MCUs such as the STM32F4, STM32L4, STM32F7, and STM32H7. These higher-end MCUs contain the large program flash size (1MiB+) and RAM (512KiB+) needed to support the QMesh system. QMesh currently uses the STM32 NUCLEO-144 development boards due to the large amount of I/O available in their "Zio" connectors (Zio connectors are a superset of the Arduino shield form factor). Attached to the NUCLEO-144 boards is a custom board that contains several major components:
1. A 1W SX126X-based LoRa module. 
2. A 128Mbit QSPI NOR flash. This is used to store configuration as well as logging information.
3. 128x32 I2C OLED display. Allows for displaying some basic status information.

## Software
QMesh currently uses the Mbed framework, and is developed with Mbed Studio and the ARMC6 compiler.  The Mbed framework provides key components such as an RTOS, drivers, and a filesystem for the QSPI NOR flash.


## Discord Development
We will be using Discord as our "chat" application for discussing things.