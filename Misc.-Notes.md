Overall theme -- LoRa can be used to implement a mesh network w/the capture effect

Synchronized flooded mesh network -- everyone retransmits at the same time, capture effect makes it work
	- Inherently self-healing
	- Nodes can join and leave easily
	- Streaming data is good for voice	
	
Capture Effect
	- Best known with FM
	- Receiver only picks up the strongest signal and ignores the weaker ones
	- SSB and AM usually do not experience this; signals add to each other
	- ISM band radios usually capture to survive others communicating
	
What is LoRa?
	- Low cost radio modem for low-cost remote sensing (e.g. years on a coin battery)
	- Uses a modulation technique called Chirp Spread Spectrum (CSS) to get much better receive sensitivity
		- 
	
Use properties of LoRa to improve the capture effect. 
	- Wobble the frequency to try to get the chirps to not overlap
	- Wobbling also allows for offsetting the chips

General protocol layout
	- TDMA with 3 timeslots per "period"
	- Transmits at first timeslot
	- Receiver receives signal, waits one timeslot, then retransmits
		- Timeslot gap gives time to decode/encode packets
		- Another advantage is that the timeslot layout gives a "second chance" to get a missed packet
		
Hardware Setup
	- Use STM32 Nucleo boards
		- Low cost (<$30 even for most powerful one)
		- Easy to use
		- Many are directly supported by Mbed Studio
	- EByte E22 LoRa module
		- SX1268 LoRa radio
		- External LNA (~2dB sensitivity improvement)
		- 30dBm power amplifier (normally, maximum 22dBm TX from SX1268)
	- Custom "shield"
		- Integrates module with SPI flash for configuration storage and logging
		- In future, will include more features (RTC battery, analog FM module, etc.)
		
Newer MCUS really enable tractably building this stuff
	- Vs. Raspberry Pi -- lower power (especially sleep), fine-grained timing control
	- STM32 MCUs can provide high performance MCUs (even have HW floating point)
		- Pentium-class performance or better (400MHz)
		- Can perform good-quality Forward Error Correction
	- Lots of RAM (256K+ SRAM, 1MB+ flash)
	- Enables a lot of useful stuff
		- RTOS -- Real-Time Operating System
		- Can write "bloated" code -- use heap memory w/automatic memory management
		- Write in C++, use C++ libraries, C libraries, etc.
		- Can implement complicated stuff like filesystems on flash or JSON parsers

Results -- 
	- Generally works -- typical PRR is 90%+ in strong signal area
	- Some locations have pathological interference cases -- less bursty
	- Appears to hurt reception at weak signal -- bursty losses
	- May consider splitting packets up into a series of smaller sub-packets and use FEC to recover from losing 1-2 sub-packets
	
New experiments --
	- Test with more intermediate nodes to see how signal gets degraded
	- Test with nearby "helper" node to see if we can recover
	- Determine how much FEC actually helps
	
Gas Balloon tracker -- 
	- 5-10 gas balloons operating at around 10000 feet
	- Competition can last a week or two (need low power consumption to run on batteries)
	- APRS coverage gaps
	- Use QMesh to relay telemetry between balloons
	- Uplink data via APRS (1200bps AFSK on 2m) -- use an RDA1846 module to provide this uplink
	- Integrate LibAPRS into codebase
	- LoRa likely provides 20dB+ advantage vs. AFSK-over-FM
	- Provides a good, field-testable intermediate project
	
FM Micro-repeaters -- 
	- Simplex FM comms
	- 1W Tx, small, runs off of solar
	- Hams communicate with micro-repeaters over normal FM radios
	- Makes QMesh more accessible/usable vs. rolling own QMesh HTs
	- Micro-repeaters encode/decode voice using codec2, and send out the encoded voice over QMesh


### Documents:
* [Coding Gains using Convolutional Codes ](http://www.eecs.umich.edu/courses/eecs555/chap9.pdf)
* [Haystack presentation about using LDPC with LoRa](https://medium.com/@patburns/announcing-haystack-xr-mode-for-lora-fbf667164933)
* [Libcorrect (easy-to-use implementation of Reed-Solomon and convolutional codes](https://github.com/quiet/libcorrect)
