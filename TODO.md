# Little things
1. Loss of filesystem when hard powered off
2. set_cfg.py still doesn't work for all cases
3. Don't repeatedly set the frequency
4. Use something else than an 50ms sleep command to slow the spinning through the mesh state machine.
5. Clean up all of the commented code
6. Add in some sort of padding for each timeslot
7. Fix the Reed-Solomon FEC
8. When rebooting, stop the LoRa radio thread
9. Start measuring the Rx timing sooner, probably best right when the handler for the SX126X starts
10. Check the timing consistency between boards using a logic analyzer
