# Current Hardware Design
Current versions of QMesh are based around the STM32 family of MCUs. The STM32 family is currently being used for QMesh because of its good software support, including by the ARM Mbed framework. Moreover, the STM32 Nucleo boards provide a low-cost, convenient development platform for Mbed development. Two boards are currently being used: the NUCLEO-F412ZG and the NUCLEO-F746ZG. Both boards cost roughly $25 on Digi-Key. The first board is based on an ARM Cortex-M4F, while the second uses a Cortex-M7F. While the latter board is considerably higher performance than the former, both boards are sufficiently powerful for QMesh's needs, and Mbed supports single-step debugging with the NUCLEO-F412ZG but not with the NUCLEO-F746ZG due to a silicon bug in the Cortex-M7 version that ST uses.

# Boards

There are several different board designs being used in the QMesh project, which mainly serve as carrier cards for different LoRa modules. Below are links to the board design files, which are zipped up KiCAD projects:

[EEPROM Shield](https://drive.google.com/open?id=1ueeo_N6TB14Pz7Nz8ymqp49NKRSyvyR8) -- Design for a shield with a 1Mbit EEPROM accessible via I2C.

[E22 Shield](https://drive.google.com/open?id=1AI4DuJ_PjgqYLy-2ykGn69X4Fo56Ov1h) -- "Carrier board" shield for a CDEBytes E22 1W LoRa module.

