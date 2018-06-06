**Brief description**  
I'm not sure what DyLoc stands for actually! But it is a localizer for kids with faces, bodies, scenes, objects, and some controls (eg. scrambled objects etc.)  
Time 4 minutes/117 IPS  
Do minimum 3 sessions, 4 is better.  


**Location**  
Franklin: Shared/ev/  
DAX:   


**Command & Counterbalancing**  
dyLocX('<<subjID>subjID>', <<sequence>sequence>, <<run>run>, <<acq>acq>)  
- subjID  = subject ID (any)  
- sequence  = conditions (an array of unique integers between 1 and 6 inclusive)  
- run  = run number (1 - 4)  
- acq  =counterbalance (1 - 4)  


**Typical order of function calls:**  
1st run:  dyLocX ('<<subjID>subjID>', [1:6], 1, 1)  
2nd run:  dyLocX ('<<subjID>subjID>', [1:6], 2, 2)  
3rd run:  dyLocX ('<<subjID>subjID>', [1:6], 3, 3)  
4th run:  dyLocX ('<<subjID>subjID>', [1:6], 4, 4)  


**Subject Instructions**  
'This experiment is made for kids, so it's pretty fun. You're just going to be seeing very short movies and animations of kids playing and things like that. Just try to stay alert and watch what's happening.'  


**Anything weird?**  
It doesn't have a "waiting for trigger" text page, it has animated circles instead - start the scan once they appear; the moving circles disappear when the trigger fires.  


**Versions**  
  
