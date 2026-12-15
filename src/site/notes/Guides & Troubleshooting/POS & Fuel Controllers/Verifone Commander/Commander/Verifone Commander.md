---
{"dg-publish":true,"permalink":"/guides-and-troubleshooting/pos-and-fuel-controllers/verifone-commander/commander/verifone-commander/","tags":["gardenEntry"],"dg-note-properties":{"topic":null,"date":"2026-05-21","tags":null}}
---

## **-----------------------------𐂿 General Information-----------------------------**


![Commander-C-18.jpg](/img/user/Assets/Images/Commander-C-18.jpg)

Commander: 192.168.31.11

Workstations: 192.168.31.10x (1,2,3,etc.)

Reload Steps
1. Load software from PC
	1. Commander is IP 192.168.31.11
	2. POS are usually 192.168.31.10x
	3. Each device is in install mode for 5 min after reboot.
2. Call the brand for a playbook
	1. Also get merchant id, dealer id, terminal id, and get a table download flagged for later 
3. Get the service id from Verifone
4. 


## **----------------------------𐂘 Troubleshooting Notes---------------------------**

- ### Situation 1
	- Every time the customer prepays for gas, once they are finished, the sale comes back asking for the money again.
		- The Commander can't communicate with the DCR.  That's the only way it knows when things are finished and how much was pumped.  Go and make sure there are no errors on the screen out at the dispenser.
- ### Situation 2
	- There is an error on screen about Onboarding not being done.  
		- A requirement of having a new Commander installed is to have it onboarded.  The owner must go to the website and create a username and password.  Then, sign into the the C-Store config and go to On boarding and put in their credentials.  It's only good for about a month, it will give a message, then it will behave forever more.  
- ### POS hesitates after each sale
	- This is almost always accompanied by a receipt printer error.  The POS is freezing while it tries and fails to print.  Fix the printer and this problem resolves too

---

_All referenced PDF links will not function in the online digital garden.  However, they are all stored on a separate server.  Refer to [PDF Manuals](https://drive.google.com/drive/folders/1n48Bhq9TUnnSCSu0JeH1byB4mHSyjdTZ) to download one individually . 


