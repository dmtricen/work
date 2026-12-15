---
{"dg-publish":true,"permalink":"/guides-and-troubleshooting/crind/gilbarco/flexpay-4/fpiv-crind/","tags":["gardenEntry"],"dg-note-properties":{"topic":null,"date":"2026-05-21","tags":null}}
---

## **-----------------------------𐂿 General Information-----------------------------**


## **-------------------------------𐂘 Step by Step Guide------------------------------**


## **----------------------------𐂘 Troubleshooting Notes---------------------------**


## CRIND BIOS

When a Flexpay IV dispenser can’t communicate with the fuel controller (be it commander, dex, etc.) it will stop loading on the screen showing “crind bios”.  I haven’t found any way to fix this without restarting the fuel controller.  This usually involves a call to 7-11, verifone, or Gilbarco.  Or, you could manually restart it.  


## Loading Monochrome

In a MOC environment (aka using a Passport), if the crind can't communicate with the EDH for any reason, it will get stuck on this message.  To resolve this...

- Check your wiring
	- I would connect to the Omnia/SSOM and try to ping the gateway.  Or you can connect to the BRCM2 and try to ping the dispenser.  If it's successful, your wiring is good.
- Check your PCN programming
	- using the managers keypad, use Command Code 40, Function Codes 1&2 and make sure that they are 7&11.  
- Check your UPM programming
	- Using your blue card, check and make sure that the number under Pump is 7 on side A and 11 on side B.
- Check Omnia/SSOM programming
	- login with your laptop and ensure it is ALSO 7&11 for sides A and B.


## Loading Application 

In an MOC environment (aka, using Passport), if the crind can't communicate with the PCN, it will stick at this screen.  To resolve this...

- Verify dispenser is not in bypass
- Verify the 2-wire is plugged into both the PCN and the Omnia/CCP.  
- Verify your getting data transmitted to the PCN via the tx/rx LEDs.


## White or Blank Screen


![BlankScreen.jpeg](/img/user/Assets/Images/BlankScreen.jpeg)

If this occurs, take a look at the PIP.  Does it have red lights?

![PIPRedLights.jpeg](/img/user/Assets/Images/PIPRedLights.jpeg)

This is a bad sign.  Finally, look at the UPM.  Are there lights on the left side?

![UPMSerial.jpeg](/img/user/Assets/Images/UPMSerial.jpeg)

If there are no lights or the top light is out then the UPM is bad and needs to be replaced.  You can also check the PIP by unplugging the usb from the UPM and plug it into a laptop that is on.  If the red lights on the PIP go out, it is good.  

---

_All referenced PDF links will not function in the online digital garden.  However, they are all stored on a separate server.  Refer to [PDF Manuals](https://drive.google.com/drive/folders/1n48Bhq9TUnnSCSu0JeH1byB4mHSyjdTZ) to download one individually . 

