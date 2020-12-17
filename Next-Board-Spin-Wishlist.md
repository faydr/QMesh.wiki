1. uSD Slot for long-term logging
2. FM Module (RDA1846S)
3. Use a 4-layer board
4. Add more LEDs (Tx, Rx, Rx Success, Rx Fail) -- Consider using an I2C I/O expander to simplify number of pins needed
5. Fix the reversed I2C SCL and SDA for the OLED display
6. Audio monitoring pins (or even a 3.5mm jack)
7. CPLD-based interface -- use a CPLD (probably paired with an SRAM for storing commandsets and buffering received data. Add a TCXO for more accurate timing as well. Such a setup should help with e.g. lowering the power consumption and improving timing accuracy for higher speeds.
