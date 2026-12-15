---
{"dg-publish":true,"permalink":"/guides-and-troubleshooting/pos-and-fuel-controllers/gilbarco-passport/passport/","tags":["gardenEntry"],"dg-note-properties":{"topic":null,"date":"2026-05-21","tags":null}}
---

## **-----------------------------𐂿 General Information-----------------------------**



## Programming

To modify settings on the passport, access the Manager Work Station (MWS) under tools.  This ONLY exists on the Server.  

## Upgrading

Once software is uploaded (a zip file), perform a store close (tools/store close).  It will then offer to execute the upgrade program after the close is complete.  


## **-------------------------------𐂘 Step by Step Guide------------------------------**


## **----------------------------𐂘 Troubleshooting Notes---------------------------**


## Passport No Poll error

Note how communication are being performed.  If the Cat6 connector is being used (see below) then you CANNOT plug in the DCM3.  It will default to that rather than use Cat6

![Omniacat6.jpeg](/img/user/Assets/Images/Omniacat6.jpeg)

![DCM3.jpeg](/img/user/Assets/Images/DCM3.jpeg)


## Dispenser Error after Server Update 

If you make a dispenser update on the Passport Server and suddenly all the dispensers go down (In my case, the error on screen was "No card pay now.  Begin fueling")
Restart the EDH.  Actually, if ANYTHING weird happens with Passport, restart the EDH.  It has some weird quirks that can only be fixed by restarting.

## Remove Stuck Sale

This process may need the EDH restarted.  

![Stucksale1.jpeg](/img/user/Assets/Images/Stucksale1.jpeg)

Note - if this doesn’t work immediately, Noah says you should redo the whole process twice, then return to the POS screen, click the phone icon, and click “Restart EDH” (this will take the entire site down for about 5 minutes).  

## Pay Cashier First error

This on the screen is usually after you install a UPM.  It’s telling you that EMV is down.  Go look at the EDH for details.  You may have to restart the edh to make it prompt you with an error.  Most likely, you’ve installed the wrong software on the UPM.  


---

_All referenced PDF links will not function in the online digital garden.  However, they are all stored on a separate server.  Refer to [PDF Manuals](https://drive.google.com/drive/folders/1n48Bhq9TUnnSCSu0JeH1byB4mHSyjdTZ) to download one individually . 


