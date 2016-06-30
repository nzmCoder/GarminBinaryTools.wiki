The output of Antonio Tabernero Galan's ASYNC program is a binary file with a *.G12 extension. The G12 file contains the raw binary output of the Garmin GPS receiver that can be converted into a Rinex observation file using Tabernero Galan's other program, GAR2RNX.    

The file contains binary messages from the GPS. Each message is put into the file starting with the command ID, followed by the size in bytes, then the payload bytes. The G12 format does not contain the frame byte prior to the command ID, and it does not contain the checksum byte or the two framing bytes that come after the checksum.  

Any escaped DLE bytes that are part of the message payload are converted to non-escaped DLE bytes. (Double 0x10's in the original stream payload are changed to single 0x10's in the G12 file.) Finally, every message is checksum verified, and any messages that fail are dropped.  

The order of actions taken by ASYNC and the resultant messages in the G12 file are described as follows:  

1. Turn off async messages just in case they were left on from a prior run.
2. Request GPS identity, response message 0xFF.
3. Query position, response message 0x11.
4. Query UTC Time, response message 0x0E.
5. Turn on one-per-second PVT messages, 0x33.
6. Wait to see at least 5 PVT messages with fix quality 3 or better.
7. Enable all async messages. Record only messages 0x36, 0x37, 0x38.
8. The last step is allowed to continue for whatever duration is specified, possibly many minutes.
9. Turn off async messages, end the program.  
