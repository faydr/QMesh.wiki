# General Timeline
1. For now, keep working on bug fixes and refinements to how the LoRa radio is used.
2. After that, start looking at getting APRS output working again
3. Try to get a small, solar-powered node up and running
4. 


# LoRa radio improvements
1. Try to get the CAD-extra-sensitivity hack working
2. Try to get soft decoding working
3. Test out simple diversity combining
4. Test out advanced diversity combining
5. Make the ultra-narrow settings work


# Next board spin wishlist
1. RS-485 UART driver to support long-distance comms between boards for diversity combining
2. DRA818V for FM 2m support. Requires the addition of a 4.2V supply and a 2m/70cm diplexer on the board.
3. Go to 4 layers?
4. Make the diplexer optional, so that we can support 33cm as an option?
5. Fix the reversed I2C signal for the display
