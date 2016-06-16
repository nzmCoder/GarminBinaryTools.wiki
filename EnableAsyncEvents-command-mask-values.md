The EnableAsyncEvents command, ID 0x1C, is configurable to emit message types and groups of message types, based on a bit-defined mask value.  William Soley documented the values for the GPS 75.  This is an extension, showing the message types observed for the etrex and GPS V.  In Soley's table as well as this table, only one byte seems to be used.  Even though the message takes 2 bytes, and even though the existing programs use 0xFFFF (setting both to all 1's) to enable all messages, I have not seen that the bits in the second byte enable any messages, so I'm guessing that is a pad byte, and the bits of it are simply ignored.


etrex  
Mask	Messages  
02 - 	0D  
04 -	14, 27  
08 -	16  
10 -	17  
20 -	36, 37, 38  
40 -	37, 38  
80 -	1A, 34, 66  
  
  
GPS V  
Mask	Messages  
01 -	none  
02 -	0D  
04 -	14, 27,  
08 -	16,   
10 -	?? 17  
20 -	36, 37, 38  
40 -	37, 38  
80 -	1A, 33  

