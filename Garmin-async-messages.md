Garmin Binary Explorer allows us to see the set of messages that a GPS receiver sends when we turn on the async messages. Some of the messages are documented by Garmin in various specifications, some are documented by Soley, Munoz, or Tabernero Galan. Some are not documented anywhere that I have found.

These are the messages sent by several Garmin receivers.

`60CSx: 06, 0E, 11, 27, 31, 33, 66, 67, 68, 72, 99, FD, FF`  
`GPS V: 06, 0D, 0E, 11, 14, 16, 17, 1A, 27, 31, 33, 36, 38, FD, FF`  
`eTrex: 06, 0D, 0E, 11, 14, 16, 17, 1A, 27, 31, 33, 34, 36, 37, 38, 39, 66, FD, FF`  
  
Notes:   
Message 0x72 is documented for the GPS18x. It is called a Satellite Data Record. It contains the sort of data that would be useful to draw the satellite status page display.  The elevation and azimuth of each SV, the status, and the SNR.  Nothing useful for a Rinex file is here.

Messages 0x67 and 0x68 are associated with the magnetic compass. They are sent only when the compass feature is turned on. Message 0x67 has the same data in every message, even across power cycles. When the compass is recalibrated, the data changes. Message 0x68 seems to settle when the GPS is held still, but changes a lot when the GPS is rotated, so this message appears to be indicating the direction.  
 
Message 0x99 is not documented anywhere I have found. I have made light attempts to figure out what it contains by examination. As yet, I can guess that similar to message 72 it contains a common section, and then 12 slots of data for each tracked SV.  The SVs are not identified (at least not using an identifiable char, but possibly the data in message 99 is assumed to be for the same SVs in the same order as they appear in message 72.

`10 99 88     // protocol hdr`  
  
`11 00 04 00  // 4 words of message common data ??`  
`BE E0 00 00`  
`68 03 00 00`  
`55 71 96 70`   
  
`E0 20 E8 3F 46 19 DF 87 69 A3  <-- Could be 10 bytes of data for each SV ??`  
`F5 BF 00 00 00 00 08 18 07 41  <-- Status says: ephemeris only, not using (note 00's)`  
`00 00 00 00 08 18 07 41 E5 82`  
`B1 3B 24 B4 82 3B BE 4D 2A 3B`  
`2C C3 DA 42 98 70 DC 3B 1D D9`  
`49 3F B2 C9 D8 40 D5 9D AC 40`  
`E1 D3 CB 40 75 9A 61 3F CE 6E`  
`A9 3F 3C 8C CB 3F 29 60 46 3F`  
`67 8C 8E 3E BC 34 FE B8 38 17`  
`53 AD 68 07 00 00 00 00 04 00`  
`00 00 00 00 00 00 00 00 00 00  <-- This slot is tracking WAAS SV`  
`00 00 00 00 00 00 00 00 00 00  <-- This slot shows "bad status"`  
  
`EF 10 03 // chk and trailer`  

New messages seen for 60CSx:   
10 68 10 22 8C 05 C0 EF CD 8F C2 24 3B 23 C2 CA 02 35 02 C1 10 03   
10 67 20 00 40 2B 44 00 80 F3 43 D1 58 9F 3F 6D FA 45 3B 00 00 00 80 08 23 6D BD F9 00 00 0F 10 00 00 00 39 10 03 
