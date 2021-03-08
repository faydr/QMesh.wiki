1. STM32F412 (64-pin LQFP package)
2. Keep the QSPI flash
3. Use a 4-layer board
4. Add more LEDs (Tx, Rx, Rx Success, Rx Fail)
5. Fix the reversed I2C SCL and SDA for the OLED display
6. Use a 3.3V LDO to supply the STM32 and other 3.3V peripherals
7. Add in a DIP switch, have pins 0 and 1 connect to BOOT0 and BOOT1 respectively
8. Add in a USB->UART bridge chip (FT232RL-REEL is a basic part at JLCPCB)
9. Have two different Micro-USB ports -- one for power, one for USB->UART
10. Have to XO's for the STM32 -- one 8MHz for the main clock, one 32KHz one for the RTC.
11. Put in a coin cell battery holder
12. Add in a Samtec connector for the ST-Link header
13. Add two HC-05 modules to allow for two different KISS devices to interface (https://github.com/hitov/kicad-radio-libraries/tree/master/footprints)



Preliminary BOM
1. LDO -- https://lcsc.com/product-detail/Low-Dropout-Regulators-LDO_AMS_AMS1117-3-3_AMS1117-3-3_C6186.html/?href=jlc-SMT
2. 22uF Tantalum cap for LDO -- https://lcsc.com/product-detail/Tantalum-Capacitors_AVX_TAJB226K016RNJ_22uF-226-10-16V_C8020.html/?href=jlc-SMT
