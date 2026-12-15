---
{"dg-publish":true,"permalink":"/guides-and-troubleshooting/pum-ps/gilbarco/dispensers-and-pumps/encore/gilbarco-dispenser-architecture/","tags":["gardenEntry"],"dg-note-properties":{"topic":null,"date":"2026-05-21","tags":null}}
---

## **-----------------------------𐂿 General Information-----------------------------**


Gilbarco dispensers are made up of two major systems, the Card Reader in Display (CRIND) and the Pump.  Both communicate with different things inside and usually communicate with each other inside the dispenser.  

---
### CRIND

This system is made up of everything you’d need to pay at the pump.  
- Flex pay architecture (2 or 4)
- Invenco architecture 

This is usually the screen, the UPM (pinpad), card reader, the CRIND logic board like [[Guides & Troubleshooting/CRIND/Gilbarco/Flexpay 4/OMNIA Board\|OMNIA]] or [[Guides & Troubleshooting/CRIND/Gilbarco/Flexpay 4/DCM2 and SSOM\|SSOM]], and the board that interprets data coming from inside called the DCM.  


---
### Pump

This system involves stuff you need to go inside and prepay for gas.  This includes the pump control node, the door display boards, the PPUs, and everything in the lower cabinet of the dispenser.  

---
### Communications

The CRIND logic board and the pump control node are usually connected so that the CRIND can turn on the pump in the event of outside card sales.  The [[Guides & Troubleshooting/CRIND/Gilbarco/Flexpay 4/DCM2 and SSOM\|DCM]] (dispenser communication module) is responsible for receiving instructions from the [[Guides & Troubleshooting/Communications/Forecourt Comms/BRCM2\|BRCM2]] and ultimately from the fuel controller over tcp/ip.  The pump control node gets instructions from the FCI and ultimately from the fuel controller on a direct connection.  



## **----------------------------𐂘 Troubleshooting Notes---------------------------**


---

_All referenced PDF links will not function in the online digital garden.  However, they are all stored on a separate server.  Refer to [PDF Manuals](https://drive.google.com/drive/folders/1n48Bhq9TUnnSCSu0JeH1byB4mHSyjdTZ) to download one individually . 

