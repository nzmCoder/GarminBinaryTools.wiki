**Q:** What does this program do?  
**A:** It sends messages to a Garmin GPS using an RS-232 connection in the binary format. It displays any responses as hex values. For certain messages it decodes the response and displays it in dedicated fields. It has a recording feature to send a sequence of messages and record the responses to create a "G12" format binary file that mimics the format recorded by the old ASYNC program.  
  
**Q:** How does it work?  
**A:** It uses undocumented messages sent by older Garmin GPS receivers when these are enabled by undocumented request messages. The best guess is that Garmin had these messages for use during manufacturing check out. In the early 2000's when these messages were first discovered, people had concerns that Garmin might remove these messages in a future firmware update.  People also had a concern that using these messages could damage the programming of the GPS receiver, which at that time would have been a costly mistake.  By now, both of these concerns are OBE. Garmin released the last firmware update over a decade ago, with these messages still available. If we stick with the messages that are currently understood, not experimenting with the messages to reprogram the firmware, there is little risk. And whatever risk there is mitigated by the fact these GPS receiver models are now old and cheap, and could be replaced in the used marketplace for $35 - $45. 
 
**Q:** What GPS receivers support this?  
**A:** Garmin receiver models prior to the "high sensitivity" models. Generally made prior to 2005. The models that give pseudo-range and carrier phase are the 12, 12XL, I, II, III, III+, V, eTrex (Summit, Venture, Legend, Vista), 60, 76.  
   
**Q:** What models have you used in your testing?  
**A:** The Garmin GPS V and the eTrex Vista.  

**Q:** What are the requirements besides the GPS receiver?
**A:** A computer with an RS-232 connection. A modern USB to RS-232 converter is okay, but a good quality RS-232 device using the FTDI chipset is recommended. The computer can be running any modern version of Windows, such as XP, 7, or 10.   

**Q:** What PC hardware are you using?  
**A:** Dell Vostro 3350 laptop. CP-US-03 serial to USB adapter. Windows 7.  

**Q:** How does post processing work?  
**A:** 

**Q:** What post processing service do you use?
**A:** 

**Q:** What kind of accuracy are you getting?
**A:** 

**Q:** How can you test the accuracy?
**A:** 
 
