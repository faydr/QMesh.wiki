# General Timeline
1. Get basic data communications working
2. Test streaming performance
3. Develop standalone node
4. Prototype streaming voice using PC
5. Get ESP32-based voice streaming working using UDP
6. Prototype streaming voice using Javascript-based client application
7. Develop ESP32-based Websockets interface communicating with a smartphone-based Javascript application

# Tasks

## Short-Term
1. Get RSV encryption properly working -- **0culus?**
2. Modify the driver to support narrow bandwidths -- **0culus?**
3. Add in aging support (via RTC-based timestamp) for checking whether we saw the same frame previously
4. Develop a JSON-based serial communications protocol, including a Python-based host interpreter that can interpret data status messages as well as set configuration.
5. Get the meshing actually working for basic frame relaying
6. Live on some sort of stepped frequency hopping that shifts frequency every (length of preamble) cycles. Make it parameterizable by the number of preamble ALOHA slots we're actually going to use.
7. Test out the narrow bandwidths with the E22 module, see how long they can transmit before the frequency drift becomes unacceptable. -- **0culus?**

## Short-Medium Term
1. Start testing streaming over the connection.
2. Develop "combined" NUCLEO-32/EEPROM/E22 board for e.g. standalone nodes
3. Prototype/test out a standalone node using the "combined" board

## Way Out there
1. Experiment with ESP32-based Wi-Fi AP connection and Websockets server.
2. Try compiling codec2 with emscripten.
3. Get codec2-encoded voice up and running on the QMesh system
