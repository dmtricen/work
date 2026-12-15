---
{"dg-publish":true,"permalink":"/guides-and-troubleshooting/pos-and-fuel-controllers/gilbarco-passport/upgrade-procedure/","tags":["gardenEntry"],"dg-note-properties":{}}
---


## Identification
1. Find the BRCM2
2. Note current version of Passport
3. Find all Passport consoles (server and all clients)
4. If Pinpads are to be replaced, find each Pinpad and note its current settings
5. Note Manager login and password
6. Note Gilbarco weekly password

## Preparation
1. Verify the current version and the version that the client wishes to upgrade to
2. Call Passport TAC and what the install path is.  For example, what maintenance packs should you install and do you need to install an intermediate os to reach your goal.  Download all the MPs needed to a usb drive for use later. 
3. Meanwhile, take pictures of everything just in case something goes wrong and it must be reloaded.  
4. Scan all databases in the System Recovery app under “Repair” ![photo-2026-12-10T15-58-12-409Z.jpg](/img/user/Assets/Images/photo-2026-12-10T15-58-12-409Z.jpg)
5. Create a new image backup of C.  Store it on the D drive.  Once done (and it may take quite some time), create a new snapshot backup.  
6. Warn the cashier and/or manager and bag off the site.  From this point on, no fuel transactions and no sales using the passport (cash is fine if they use another system or paper).

## Installation
1. Locate the upgrade file in the OS usb
	1. When you plug in the usb, several drives will appear.  Check them all and find one that has an “ASU” and “Hardware” folders.  You’ll find the upgrade file in the ASU folder.  
2. Copy the upgrade file to the D:/Gilbarco/SWUpgrade/DOWNLOAD folder and watch it disappear.
3. Wait for the system to prompt you that the software is ready to install.  DONT RESTART.  Open the Install Passport Application Software program in the Image Control Panel.  Select both check boxes and hit install. 
4. After the installation is done, check the network settings and verify they are present.  If so, open the sales screen.  Once you push the dispenser software, you will see them begin updating themselves.  

## Dispenser Upgrade
- Most upgrades will require the dispensers to be upgraded to work with the new Passport operating system.  Go to Gold Docs on the Gilbarco Extranet and download SB3211.  It will inform you as to what version of software you should install.  
1. Connect laptop to the BRCM2 and set your Network Interface Card to an appropriate ip address (most likely 10.5.55.200g
2. Open the M7 Maintenance Tool and click “Multi-Unit Update”
3. Using the pictures you took of the Forecourt setup and add the ip address of each dispenser you wish to update
4. Select each dispenser using the checkboxes, click “Software Update”, and select the appropriate software to install![photo-2026-12-10T16-40-26-949Z.jpg](/img/user/Assets/Images/photo-2026-12-10T16-40-26-949Z.jpg)
5. Go to the Passport server and open the sales screen.  Watch the dispensers as they begin downloading software.  They will change status several times during this process.  I usually expect 30 min or so to complete the downloads.  

## M400 Pinpad upgrade
- Frequently the customer will want to replace their mx950s with m400s due to the old ones going end-of-life soon.  If so, here’s the process.

1. Ensure you have the ip address info for each Pinpad.
2. Unplug and remove each Pinpad and the base that’s screwed into the counter (the base doesn’t work for the m400).  Keep up with the network cable as we will need it.
3. Pull the network cable and power cable down under the counter.  
4. Install the new base(s) where the old ones were. 
5. Replace the old power cable with the new one in the M400 box.  Then run the data cable (the one with the black box on one end) up to the top of the counter leaving the box side under the counter.  
6. Plug the data cable into the m400 and install on the base.  
7. Plug the power cable into the data cable box but don’t plug in the network cable yet.  
8. The m400 will start to boot up.  Change the ip address and other settings as appropriate for that location. 
9. Install the RKL (instructions below)
10. Now plug in the network cable and make sure that the Pinpad advances past the “Gilbarco Production Device” screen.  If it doesn’t, change its ip address and on the server and see if that fixes the issue (usually does).

## RKL Install
