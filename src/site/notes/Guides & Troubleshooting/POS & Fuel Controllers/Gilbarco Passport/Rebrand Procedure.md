---
{"dg-publish":true,"permalink":"/guides-and-troubleshooting/pos-and-fuel-controllers/gilbarco-passport/rebrand-procedure/","tags":["gardenEntry"],"dg-note-properties":{"topic":null,"date":"2026-05-21","tags":null}}
---


## **-----------------------------𐂿 General Information-----------------------------**


## **-------------------------------𐂘 Step by Step Guide------------------------------**

1. Have cashiers count down their till and perform a day close. 
	1. Verify that a day close has gone through with support. 
2. Take pictures of EVERYTHING in the MWS.  You never know what you’ll need. 
3. Put your Passport software usb into the Server and restart.  
4. Hit f7 and enter password PASSASC
5. Select Clean Image and select the correct image to load.
	1. Check the Model number on the back of the screen.  If it ends in 60, install PS60.
6. The server will prompt for information then stop at a login screen.  Move on to the client
7. Perform the same procedure with the client.
8. The client will eventually prompt for its number.  Answer with 001 for the first and so on.  Complete the same way as the server and move onto the EDH.
9. Open the EDH and replace the ibutton. 
10. Load software on the EDH the same way as before.  
11. Download SB3211 from the Extranet.  Use it to identify any maintenance pack needed for this version of Passport.  Download it and stick it on a USB.  
12. Return to server.  Use CTRL ALT P to run the windows explorer.  Use this to copy the maintenance pack. 
13. To update/install maintenance packs, copy them into the folder D:/Gilbarco/SWUpgrade/Download/
14. Wait for the warning window telling you that the software is ready.  Now use Install Passport Software to install it on all machines.  
15. Once software is installed, log into the server with user and password 91 / 91
16. Activate the feature bundles by calling Gilbarco.  
17. Update all UPMs to the version needed on SB3211.  Use the BRCM2 and the “Multiunit Update” feature in the M7 maintenance tool.  

- Sr32 error.  System recovery clear mismatch and edh dashboard/platform support/connect and clear
- EMV download
- Registers must be initialized 

Reload Passport
- USB in port
- Restart
- Hit f7 to enter bootmenu
- password : passasc (possibly all caps)
- Select passport image


Update order
1. Passport Software
2. Maintenance Packs
3. CPI cert
4. Sectigo cert

Note: call TAC and understand the upgrade path for the processor you are using
(Or, lookup network addendum for processor under “quick fix”)

Passport upgrade document is SB3211


Refuel#(storenumber)!

## **----------------------------𐂘 Troubleshooting Notes---------------------------**


---

_All referenced PDF links will not function in the online digital garden.  However, they are all stored on a separate server.  Refer to [PDF Manuals](https://drive.google.com/drive/folders/1n48Bhq9TUnnSCSu0JeH1byB4mHSyjdTZ) to download one individually . 

