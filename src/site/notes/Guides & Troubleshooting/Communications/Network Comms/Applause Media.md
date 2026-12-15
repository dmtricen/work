---
{"dg-publish":true,"permalink":"/guides-and-troubleshooting/communications/network-comms/applause-media/","tags":["gardenEntry"],"dg-note-properties":{"aliases":["Applause Media Troubleshooting"],"tags":["gardenEntry"],"share_link":"https://share.note.sx/do8enmg9","share_updated":"2025-01-29T13:21:34-05:00","topic":null,"date":"2026-05-21"}}
---

> [!INFO]- A PDF is available for this information
> [ApplauseMediaServerManuel.pdf](/img/user/Assets/PDFs/ApplauseMediaServerManuel.pdf)
> 
> <iframe src="/img/user/Assets/PDFs/ApplauseMediaServerManuel.pdf" width="100%" height="900px" title="ApplauseMediaServerManuel.pdf" style="border:1px solid #ccc;"></iframe>

## **-----------------------------𐂿 General Information-----------------------------**

>>>How to reimage
1) have an applause installation usb
2) Turn off the applause server by pressing and holding the off button
3) Plug in the usb (any slot will do)
4) Turn on the server 
5) Wait 20 min (sometimes it beeps 3 times when done, sometimes not) then turn off server and remove usb
6) Turn on server

>>>Configuration
1) the applause server is on the same network as the dispensers.  Plug your laptop into the brcm2
2) Assign your laptop an address of 10.5.48.233
3) Go to address 10.5.48.66
4) Username: gilbarco  Password: admin
5) Lookup the site on the extranet page for applause sites
6) Use that information to configure the server
7) Remember to change your up address to one similar to the address you give the applause server so you can keep accessing it


![ApplauseMediaServer.jpg](/img/user/Assets/Images/ApplauseMediaServer.jpg)


---
### Install and Registration

When you get the server up and running it will want to register.  It will FAIL TO REGISTER if it doesn’t have specific access to the internet.  When it fails, go to diagnostics and click test connection.  It’ll take a while, but the two entry’s to the Gilbarco control center needs to pass.  If they don’t, you are being blocked or have no internet.  Talk to the MNSP.  Make sure these things are true:
- Ports 80 and 443 from the media server to the internet are whitelisted (access to the control center)
- Port 53 from the media server is white listed (access to the dns server)
- Ensure they see traffic connecting from the dispensers to the media server.  


## **----------------------------𐂘 Troubleshooting Notes---------------------------**

- It is possible that the server will have an up address of 10.5.55.66.  I ran into this at a Duck Thru.  

- If at a Mako/BP site: you CAN NOT use both Ethernet ports.  The mako will deny all the traffic.

---

_All referenced PDF links will not function in the online digital garden.  However, they are all stored on a separate server.  Refer to [PDF Manuals](https://drive.google.com/drive/folders/1n48Bhq9TUnnSCSu0JeH1byB4mHSyjdTZ) to download one individually . 
