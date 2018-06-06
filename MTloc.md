**Brief description**  
A low-level vision localizer that contrasts small-scale dot 'noise' that's either drifting coherently in one direction, or moving randomly.  
Time: 4.5 minutes/137 IPS  
2 sessions  


**Location**  
Franklin: Shared/ev/0_LOCALIZERS/evMTLoc/  


**Command & Counterbalancing**  
In Matlab: MTLoc_ev('subid',1)  
Counterbalancing: Last parameter is 1 or 2  


**Subject Instructions**  
'This is a lower-level vision test, so you're going to be seeing just dots or static moving around. There will be some instructions on the screen to start that explains it a little more, but your task is just to press button number 1 whenever the red dot fades.'  


**Anything weird?**  
Timing at the beginning is confusing, the subject paces themselves through the instructions! Don't try to start the exp and scan simultaneously or else the trigger may come before the script is looking for it. Wait until the participant reaches the screen that says 'waiting for trigger'  


**Versions**  
Just one  
