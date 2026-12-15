---
{"dg-publish":true,"permalink":"/guides-and-troubleshooting/pum-ps/gilbarco/dispensers-and-pumps/encore/encore-700-programming/","tags":["gardenEntry"],"dg-note-properties":{"tags":["gardenEntry"],"topic":null,"date":"2026-05-21"}}
---

> [!INFO]- Encore PCN Programming Guide
> [Encore PCN Programming.pdf](/img/user/Assets/PDFs/Encore%20PCN%20Programming.pdf)
> 
> <iframe src="/img/user/Assets/PDFs/Encore%20PCN%20Programming.pdf" width="100%" height="900px" title="Encore PCN Programming.pdf" style="border:1px solid #ccc;"></iframe>


## **-----------------------------𐂿 General Information-----------------------------**


91 - 49 - Nozzle Guard
	5 - this sets it to “uses crind”

90 - Type of pump
—— 1 -  1 product 1 hose
—— 13 - 3 product 1 hose blender
—— 6   - 3 product straight grade
—— 17 - 3 grade 1 hose blender +1

82 - Calibration can size
	5 - Five gallons

72 - blend ratios (must use security switch)
	(100, 65, to
71 - Volume unit type
	1 - US Gallons

49 - Prestarts
	1 - 2
	2 - 1

20 - Prices {top # is side (3 is both sides)}
        First sub # is grade (1-6)

40 - Pump Numbers
	1 - is A-side (with security switch)
	2 - is B-side
         (Leave on 7&11 when using passport)

---

80 - Max Flow (default 10 gallons)
	1 - side A
	2 - side B
	change to 98 for high flow

96 - Dispenser Model
	5 - 500 S
	7 - 700 S

92 - Sides
	 1 - Both sides exist


![CommonProgramming.jpg](/img/user/Assets/Images/CommonProgramming.jpg)




## **----------------------------𐂘 Troubleshooting Notes---------------------------**


# High Flow Diesel Issues

Does the flow suddenly stop and go?   Check code 80 Max Flow.  You’ll find it’s at default.  Needs to be 98.

---
# Encore Flow Rate

Once 2 gallons of fuel have been dispensed, press the #5 key on the manager’s keypad, on the money/volume display, the monetary value will be replaced with the current gallons per minute the dispenser is clocking in – this works when the dispenser is in standalone as well as in normal operating mode and will work on high flow diesels as well. For best results, dispense at least 5 gallons of fuel WITHOUT slowing the flow rate down or having the nozzle click off.

---
# Selects Grade w/o Button

In the case you have an encore and it auto selects a grade instead of letting you press a button (I’ve only seen this happen on single product pumps), you correct this behavior with CC 91.  

FC 2 and FC 12 are defaulted to 1.  The only other option for either of those is 2.  Try different combinations of those function codes and see which one will let you press the button.  In my case, I needed FC 12 to be 2 and FC 2 to be default 1.  


---

_All referenced PDF links will not function in the online digital garden.  However, they are all stored on a separate server.  Refer to [PDF Manuals](https://drive.google.com/drive/folders/1n48Bhq9TUnnSCSu0JeH1byB4mHSyjdTZ) to download one individually . 

