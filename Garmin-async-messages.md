Garmin Binary Explorer allows us to see the set of messages that a GPS receiver sends when we turn on the async messages. Some of the messages are documented by Garmin in various specifications, some are documented by Soley, Munoz, or Tabernero Galan. Some are not documented anywhere that I have found.

These are the messages sent by several Garmin receivers.

60CSx: 06, 0E, 11, 27, 31, 33, 66, 72, 99, FD, FF

GPS V: 06, 0D, 0E, 11, 14, 16, 17, 1A, 27, 31, 33, 36, 38, FD, FF

eTrex: 06, 0D, 0E, 11, 14, 16, 17, 1A, 27, 31, 33, 34, 36, 37, 38, 39, 66, FD, FF
  
Notes: The 72 message is documented for the GPS18x. It is called a Satellite Data Record. It contains the sort of data that would be useful to draw the satellite status page display.  The elevation and azimuth of each SV, the status, and the SNR.  Nothing useful for a Rinex file is here.