# Unit Tests

_Things to put in an automated test suite for QMesh_

## Basic packet testing
1. Iterate through different parameters -- bandwidth, spreading factor, and packet size. These are accomplished by changing the size.
2. For each test, do something like 100 packets, record the receive rate


## FEC/Interleaving testing
1. Add an FEC test mode that randomly introduces bit errors.
2. For each packet test, produce a PRR value
3. Change around packet sizes, etc. for different tests.


## KISS testing
1. Test different KISS frame sizes up to the maximum KISS frame size allowed.
2. Change around the frame sizes too.
3. Try some streaming testing -- measure how long a bunch of frames take.


## Configuration storage testing
1. Send out an altered configuration.
2. Read it back, see if it's the same.
