Welcome to the Jet-Bike wiki!

# Messages possible by the ECU
The ECU constantly sends out serial data with stats about the engine. This via the EDT-sio connector on the ECU. This data can change in each state the engine is in. ( Engine off, or running ... )
The data send by the ECU is always 16 bytes long. There are 2 lines on the EDT so I have to check which line is send to get the required data out of it.

