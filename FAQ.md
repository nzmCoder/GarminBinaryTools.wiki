**Q:** What does this program do?  
**A:** It sends messages to a Garmin GPS using an RS-232 connection in the binary format. It displays any responses as hex values. For certain messages it decodes the response and displays it in dedicated fields. It has a recording feature to send a sequence of messages and record the responses to create a "G12" format binary file that mimics the format recorded by the old ASYNC program. It calls GAR2RNX to convert the G12 file into a standard Rinex observation file that can be post processed to attain a very accurate position.  

**Q:** How does this work?  
**A:** It uses undocumented messages sent by older Garmin GPS receivers when these are enabled by undocumented request messages. The best guess is that Garmin had these messages for use during manufacturing check out. In the early 2000's when these messages were first discovered, people had concerns that Garmin might remove these messages in a future firmware update.  People also had a concern that using these messages could damage the programming of the GPS receiver, which at that time would have been a costly mistake.  By now, both of these concerns are OBE. Garmin released the last firmware update for these over a decade ago, with the messages still available. If we stick with the messages that are understood, not experimenting with the messages to reprogram the firmware, there is little risk. And whatever risk remains is mitigated by the fact these GPS receiver models are now old and cheap, and could be replaced in the used marketplace for $35 - $45. 
 
**Q:** What GPS receivers support this?  
**A:** Garmin receiver models prior to the "high sensitivity" models, generally made prior to 2005. The models that are believed to give pseudo-range and carrier phase include at least the 12, 12XL, II, III, III+, V, eTrex (Summit, Venture, Legend, Vista), 60, and 76.  If the model has an "x" in the name, e.g. "60CSx", it is too new and will not work.   
   
**Q:** What models have you used in your testing?    
**A:** The Garmin GPS V and the eTrex Vista.    

**Q:** What are the requirements besides the GPS receiver?  
**A:** A computer with an RS-232 connection. A USB to RS-232 converter is fine, in fact many of the good quality USB RS-232 devices using the FTDI chipset are better than the cheap RS-232 ports built into the motherboard. The computer can be running any modern version of Windows, such as XP, 7, or 10.   

**Q:** What PC hardware are you using?  
**A:** Dell Vostro 3550 laptop. CP-US-03 Serial to USB adapter. Windows 7.  

**Q:** How do I post process the output?  
**A:** When properly configured to use GAR2RNX, the output is a Rinex observation file. This file can be post processed using various software or services, provided they support single frequency "L1 only" Rinex files. RTKLIB may work, have not tried it. Currently OPUS does not support L1 only data. Canada's CSRS PPP service can handle L1 only data.  

**Q:** What post processing service do you use?  
**A:** Canada's CSRS PPP service. Registration is required, but is free. It is a global service, you don't have to live in Canada or be measuring a point in Canada.  

**Q:** What kind of accuracy are you getting?  
**A:** Typically in the range of 4 to 6 decimeters, according to the 95% sigma values.  I have repeatedly measured a single point, and the values are consistent with that.  

**Q:** Is the program ASYNC still needed?  
**A:** I don't use it much, but it has different features than GarminBinary so it might be useful. I have tried to fix its serial port problems, but I don't agree with its logic of opening and closing the serial port many times during operation.  I haven't entirely eliminated errors when using the eTrex with ASYNC.  
  
**Q:** What is a good example command line for ASYNC?  
**A:** This one works for me:  
`async -p \\.\COM16 -rinex -t 900 -o myfile.g12`  
Note that the com port uses the "fully qualified" form to specify in this example COM16.  Note sure why, but for me this was necessary to make it work.  

