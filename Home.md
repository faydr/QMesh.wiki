# Welcome to the QMesh wiki!

## Forward Error Correction (FEC)
QMesh is currently working to implement Forward Error Correction (FEC) into its communications stack. While LoRa does provide some built-in forward error correction, it's a fairly basic Hamming code. By using more advanced codes (RSV, LDPC, turbo, etc.), we can probably improve the receive sensitivity of the radio. Moreover, these more-sophisticated codes may enable lower Packet Error Rates (PER) under the challenging, collision-rich environment of a synchronized flooded mesh. Currently, I am investigating using Reed-Solomon and convolutional codes from the Libcorrect project. While LDPC and turbo codes are better codes (i.e., they get closer to the Shannon channel capacity limit while being less computationally-complex), Libcorrect seems to require less implementation effort to use. As a result, QMesh will start off with the FEC provided by Libcorrect.

### Documents:
* [Coding Gains using Convolutional Codes ](http://www.eecs.umich.edu/courses/eecs555/chap9.pdf)
* [Haystack presentation about using LDPC with LoRa](https://medium.com/@patburns/announcing-haystack-xr-mode-for-lora-fbf667164933)
* [Libcorrect (easy-to-use implementation of Reed-Solomon and convolutional codes](https://github.com/quiet/libcorrect)

## Hardware
QMesh currently uses STM32 Nucleo boards with Mbed/Arduino shields. Two shields are used: an [SX1272](https://os.mbed.com/components/SX1272MB2xAS/) (or [https://os.mbed.com/components/SX1276MB1xAS/](SX1276)) Mbed shield, and a home-grown EEPROM shield for storing configuration and potential future logging ([KiCad Project](https://drive.google.com/open?id=1ueeo_N6TB14Pz7Nz8ymqp49NKRSyvyR8)). I am currently working on adapting some 1W modules to the Arduino/Mbed shield form factor, which should hopefully allow for considerably longer ranges in the future.

For Nucleo boards, please choose one that is supported by Mbed. If you don't want to have to spin a carrier card, you will want one with a Zio/Mbed connector (e.g. the Nucleo-144 boards), which will allow you to use Arduino shields with it. I am currently using two different boards for developing QMesh: the NUCLEO-F412ZG and the NUCLEO-STM32F746ZG. Both are roughly $25 on Digi-Key before S&H. For development, I would recommend the former board, as it is supported by PyOCD for single-step debugging. The latter board is interesting as it has a powerful Cortex-M7 running at 216MHz (the other board has a Cortex-M4 running at 100MHz). Either MCU should be capable enough (256KB+ SRAM, 1MB Flash), though the Cortex-M7 may be useful in the future for powerful EDAC schemes and/or audio encoding/decoding.

## Building
QMesh currently uses the Mbed framework. Please see [these instructions](https://os.mbed.com/docs/mbed-os/v5.12/tools/installation-and-setup.html) for setting up the Mbed CLI. The CLI will allow you to finish configuring and initializing the project as well as building the project and flashing it to a board. You will also need a C/C++ compiler. ARMC6 and GCC seem to work fine (ARMC6 comes with Mbed Studio, but you have to purchase otherwise), although ARM's compiler appears to produce smaller binaries. Using the previously-recommended boards, code size is largely irrelevant, since QMesh uses less than 150KB of flash, and under 32K of SRAM.

I am using Mbed Studio for a lot of the development, since it provides a reasonably easy-to-use IDE. You can download it [here](https://os.mbed.com/studio/). Note that it is an alpha version, so there's various quirks and brokenness about it. That being said, it does its job reasonably well. Note that it comes with the ARMC6 compiler. While you can load code on either of the previously-mentioned STM32 nucleo boards, only the NUCLEO-F412ZG supports single-step debugging.

Once the tools are installed, clone the QMesh repo. Everything you need should be there, except for `mbed-os`. To get `mbed-os`, type `mbed new .` in the directory that you just cloned. Doing this will cause the Mbed tools to clone `mbed-os` into the directory. Note that `mbed-os` is pushing almost a gigabyte of source, so you might want to make some coffee while you wait. After that's checked out, you should be good to go, either with the command line or with Mbed Studio. The initial compile will take some time, as it has to compile the whole of `mbed-os`.


## Discord Development
We will be using Discord as our "chat" application for discussing things.