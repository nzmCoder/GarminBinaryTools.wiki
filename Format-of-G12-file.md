The output of Antonio Tabernero Galan's ASYNC program is a binary file with an extension of *.G12.  Here are some notes on the order and contents of a G12 file suitable for making a Rinex observation file with GAR2RNX.   

The file contains binary messages from the GPS. Each message is put into the file starting with the command ID, followed by the size in bytes, then the payload bytes. To state it clearly, the G12 format does not contain the frame byte prior to the command ID, and it does not contain the checksum byte or the framing bytes that come after the checksum.  

Any escaped DLE bytes that are part of the message payload are converted back to non-escaped DLE bytes. (Double 0x10's in original stream payload are changed to single 0x10's in the G12 file.) Finally, every message is checksum verified, and any messages that fail are dropped.  

The order of actions taken by ASYNC and the resultant messages in the G12 file are as described:  

1. Turn off async messages just in case they were left on from a prior run.
1. Request GPS identity, response message 0xFF.
2. Query position, response messgae 0x11.
3. Query UTC Time, response message 0x0E.
4. Turn on One per second PVT messages, 0x33.
5. Wait to see at least 5 PVT messages with fix quality 3 or better.
6. Enable all async messages. Record only messages 0x36, 0x37, 0x38.
7. The last step is allowed to continue for whatever duration is specified, possibly many minutes.
