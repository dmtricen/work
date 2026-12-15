---
{"dg-publish":true,"permalink":"/guides-and-troubleshooting/at-gs/veeder-root/plld-troubleshooting/","tags":["Veeder-Root","gardenEntry"],"dg-note-properties":{"tags":["Veeder-Root","gardenEntry"],"topic":null,"date":"2026-05-21"}}
---

> [!INFO]- PLLD Troubleshooting Guide
> [[PLLD Troubleshooting .PDF]] 
> 
> ![[PLLD Troubleshooting .PDF]] 


## **-----------------------------𐂿 General Information-----------------------------**

### 3.0 Test
---

In order for the test to fail and go into PLLD shutdown, the test will turn on the motor, stop the motor, measure the psi, then measure the psi again after several seconds.  It will do this 2 times.  If the starting psi and the second test psi are different by 10-12 psi, it fails.  



## **----------------------------𐂘 Troubleshooting Notes---------------------------**

### Gross Line Failure Troubleshooting
---


During a gross test, the pump turns on and the console records the pressure (Pon). Then, the pump turns off and two additional pressure readings (P1 and P2) are recorded. If the pressure drops below 12 psi, the gross line test fails, and an alarm will be displayed.

- Check for visible leaks – STP sump and under all dispensers.
- Verify the tank is not out of fuel. An empty tank will prevent a line from properly pressurizing.
- Check for other alarms on the console. Depending on console programming, other alarms might prevent a manual gross line test from running.
- Check the line’s pressure.

### Accessing PLLD Records

#### - TLS-450PLUS

Menu > Diagnostics > PLLD > 3.0 gph Tests  
This screen displays the five most recent passes and five most recent fails per line.

#### - TLS-350

1. Press MODE for DIAG MODE
2. FUNCTION to PRESSURE LINE LEAK DIAG
3. STEP to 3.0 DIAG
4. Press PRINT

The printout will display the five most recent passes and fails for the line selected.

- Run a manual gross line test.

### Troubleshooting Examples:

![PLLD Gross line failure examples](https://www.veeder.com/us/sites/veeder.com.us/files/inline-images/TSN-Gross-Line-Failure-Examples.jpg)

#### Possible Causes for Each Example:

|                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Example 1**<br><br>- Line leak<br>- Incorrect programming - line type or line length<br>- Bad check valve<br>- Bad blender valve<br>- Bad dispenser valve<br>- Bad air purge screw (The Red Jacket)<br>- Bad SwiftCheck valve (Standard Red Jacket)<br>- Bad packer o-ring (Standard Red Jacket) | **Example 2**<br><br>- Tripped circuit breaker<br>- Relay is not activating/Pump is not turning on<br>- Bad starting capacitor<br>- Bad ump<br>- Out of fuel<br>- Catastrophic leak (worst case)                                                                                                      |
| **Example 3**<br><br>- Air in the line<br>- Sticky pump control relay<br>- Bad pressure relief check valve (The Red Jacket)<br>- Partially clogged functional element or vent path (Standard Red Jacket)                                                                                           | **Example 4**<br><br>- Blender valve leaking<br>- Bad air purge screw (The Red Jacket)<br>- Faulty check valve (The Red Jacket or Standard Red Jacket)<br>- Bad packer o-ring (Standard Red Jacket)<br>- Bad SwiftCheck valve (Standard Red Jacket)<br>- Dispenser - bad handle signal or drive board |

### PER TST NEEDED ALM
---

This means the line has not passed a periodic test in 30 days.  Check for .2 test failures.  If you don’t see any, check under No Vent Abort Tests.  If you have multiple aborts, check to make sure the relay isn’t getting stuck on and check the [[Red Jacket Functional Element \| functional element and check valves]]. 


---

_All referenced PDF links will not function in the online digital garden.  However, they are all stored on a separate server.  Refer to [PDF Manuals](https://drive.google.com/drive/folders/1n48Bhq9TUnnSCSu0JeH1byB4mHSyjdTZ) to download one individually . 

