Garmin Binary Explorer can communicate with Garmin receivers using the serial binary interface. The baud rate is adjustable.

It supports sending the following messages:
* 0x06, ACK (any response)
* 0x0A, Query (Lat/Lon, UTC, Start PVT, Stop PVT)
* 0x1C, Async Messages (On and Off)
* 0x30, Change Baud 
* 0xFE, Request Identity

It supports decoding the following messages:
* 0x31, Baud change response
* 0x33, PVT (Position, Velocity, Time)
* 0x11, Latitude/Longitude
* 0x0E, Current UTC Time
* 0xFF, Identity
* 0xFD, Identity, Extended

In addition, it supports receiving any message whether known or unknown, and displaying as hex bytes.


  