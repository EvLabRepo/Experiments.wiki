**Brief description**  
Finding an articulation localizer.  
ACTIVE VERSION:  
4 11.5 minute runs (about 50 minutes)  
347 IPS  
1 session  


**PASSIVE VERSION:  
4+ 7 min runs  
230 IPS  
1 session  


**Important : Participants cannot be in both active and passive conditions**  


**LOCALIZERS: LangLoc and MD**  


**Location**  
Franklin: Shared/ev/ArticulationProgram  


**Parameter explanation**  
Give an explanation for the inputs!  
Example:  
Matlab>  dyLocX('<<subjID>subjID>', RandNum, <<run>run>, <<active/passive>active/passive>)  
- subjID  = subject ID (any)  
- rand num = a random number between 1 and 100 (should be different for every run)  
- run  = run number (1 - 4); if you have time for more than 4, change the subject name to subjID_again  
- passive/active = 1 for active, 0 for passive. SHOULD BE 1  


**Typical order of function calls**  
Example:  
1st run: Articulation  ('<<subjID>subjID>', 19, 1)  
2nd run: Articulation  ('<<subjID>subjID>', 57, 2)  
3rd run: Articulation ('<<subjID>subjID>', etc, 3)  
4th run:  Articulation('<<subjID>subjID>', etc, 4)  


**(if spare time)**  
5th run:  Articulation('<<subjID_again>subjID_again>', etc, 1)  
Subject Instructions  
experiment is somewhat strange. You will watch videos of a blonde woman singing, speaking, humming, making faces, and moving her hands. After each video, there will be a few seconds where the screen says, "Repeat." Your job is to repeat what the woman has done while staying as still as possible; it's helpful to clench your jaw. For the hand movements, you can move your hand normally (because we're only recording your hands).  


**Anything weird?**  
Videos are hard, so sometimes this program crashes  


**Versions**  
One version (Artic_Act)  


**Science time!**  
