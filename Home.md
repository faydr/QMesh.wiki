# Welcome to the QMesh wiki!

## Forward Error Correction (FEC) docs: 
* [Coding Gains using Convolutional Codes ](http://www.eecs.umich.edu/courses/eecs555/chap9.pdf)

## Hardware
QMesh currently uses STM32 Nucleo boards with Mbed/Arduino shields. Two shields are used: an [SX1272](https://os.mbed.com/components/SX1272MB2xAS/) (or [https://os.mbed.com/components/SX1276MB1xAS/](SX1276)) Mbed shield, and a home-grown EEPROM shield for storing configuration and potential future logging ([KiCad Project](https://drive.google.com/open?id=1ueeo_N6TB14Pz7Nz8ymqp49NKRSyvyR8)). I am currently working on adapting some 1W modules to the Arduino/Mbed shield form factor, which should hopefully allow for considerably longer ranges in the future.

For Nucleo boards, please choose one that is supported by Mbed. If you don't want to have to spin a carrier card, you will want one with a Zio/Mbed connector (e.g. the Nucleo-144 boards), which will allow you to use Arduino shields with it. I am currently using two different boards for developing QMesh: the NUCLEO-F412ZG and the NUCLEO-STM32F746ZG. Both are roughly $25 on Digi-Key before S&H. For development, I would recommend the former board, as it is supported by PyOCD for single-step debugging. The latter board is interesting as it has a powerful Cortex-M7 running at 216MHz (the other board has a Cortex-M4 running at 100MHz). Either MCU should be capable enough (256KB+ SRAM, 1MB Flash), though the Cortex-M7 may be useful in the future for powerful EDAC schemes and/or audio encoding/decoding.

## Building
QMesh currently uses the Mbed framework. Please see [these instructions](https://os.mbed.com/docs/mbed-os/v5.12/tools/installation-and-setup.html) for setting up the Mbed CLI. The CLI will allow you to finish configuring and initializing the project as well as building the project and flashing it to a board. You will also need a compiler. ARMC6 and GCC seem to work fine (ARMC6 comes with Mbed Studio, but you have to purchase otherwise), although ARM's compiler appears to produce smaller binaries. Using the previously-recommended boards, code size is largely irrelevant, since QMesh uses less than 150KB of flash, and under 32K of SRAM.

I am using Mbed Studio for a lot of the development, since it provides a reasonably easy-to-use IDE. You can download it [here](https://os.mbed.com/studio/). Note that it is an alpha version, so there's various quirks and brokenness about it. That being said, it does its job reasonably well. Note that it comes with the ARMC6 compiler. While you can load code on either of the previously-mentioned STM32 nucleo boards, only the NUCLEO-F412ZG supports single-step debugging.
