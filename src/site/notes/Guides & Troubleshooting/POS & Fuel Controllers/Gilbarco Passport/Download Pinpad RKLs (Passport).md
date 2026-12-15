---
{"dg-publish":true,"permalink":"/guides-and-troubleshooting/pos-and-fuel-controllers/gilbarco-passport/download-pinpad-rk-ls-passport/","tags":["gardenEntry"],"dg-note-properties":{"topic":null,"date":"2026-05-21","tags":null,"share_link":"https://share.note.sx/d9bgtmfg","share_updated":"2026-10-29T13:23:57-04:00"}}
---

> [!INFO]- A PDF is available for this information
> [M400PassportGuide.pdf](/img/user/Assets/PDFs/M400PassportGuide.pdf)
> 
> <iframe src="/img/user/Assets/PDFs/M400PassportGuide.pdf" width="100%" height="900px" title="M400PassportGuide.pdf" style="border:1px solid #ccc;"></iframe>


## **-----------------------------𐂿 General Information-----------------------------**

![Passportpinpad1.jpeg](/img/user/Assets/Images/Passportpinpad1.jpeg)


## **-------------------------------𐂘 Step by Step Guide------------------------------**

### What you need
1. You need to order the RKL from Verifone (for our purposes, we have the office order it).  Supply them with the Serial Number of the pinpad and the Brand of the store (BP, Exxon, etc.)
2. Computer with internet access
3. USB drive


---
### The Proceedure

1. Wait for the email that informs you that the RKL has been ordered and being created.  
2. Once you receive it, open the email and note the order number (starts with WEB-)
3. Go to the Verifone premier site and login
4. Under View > VeriShield Remote Key, select Recent VRK Requests
5. Find the order number and click it 
6. Scroll down to the box titled “Search Key Files to Download” and click the Download button
7. It will pop up a window and immediately download the RKL without you clicking anything. 
8. Once it’s downloaded, copy the file over to your USB drive. 
9. Connect the USB drive to the Pinpad
	1. Connect the USB drive to the usb dongle THEN connect that to the Pinpad power brick in the usb port
	2. ![USBDongle.jpeg](/img/user/Assets/Images/USBDongle.jpeg)
10. Now, follow the procedure in the manual [M400PassportGuide.pdf](/img/user/Assets/PDFs/M400PassportGuide.pdf) on page 37.

## **----------------------------𐂘 Troubleshooting Notes---------------------------**

## Pinpad(s) show the green bar “Gilbarco Production Device” across the top
- This means it is ready to accept a connection to the server.  Check all connection related items
	- Check the network cable
	- Try to ping the ip address from the server
	- If all else fails, change the ip address to a new unused one (10.5.55.15 or so) on both the Pinpad and on the server and test.
	![photo-2026-12-07T21-11-02-063Z.jpg](/img/user/Assets/Images/photo-2026-12-07T21-11-02-063Z.jpg)



---

_All referenced PDF links will not function in the online digital garden.  However, they are all stored on a separate server.  Refer to [PDF Manuals](https://drive.google.com/drive/folders/1n48Bhq9TUnnSCSu0JeH1byB4mHSyjdTZ) to download one individually . 

