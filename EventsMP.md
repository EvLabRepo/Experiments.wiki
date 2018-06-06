**Brief description**  
Melissa's experiment on categorization of event components like manner, path, and agent. Features little shapes with eyes moving around in a simple scene.  
Time: 6 minutes/180 IPS  
How many sessions? Five  


**Location**  
Franklin: Shared/TriangleEventsMP/  


**Command & Counterbalancing**  
Matlab> eventsMP('subid',1,1)  
The first parameter should always be the same for the subject (1-5) and the second should change each time.  
So, e.g.  
eventsMP('subid',3,1)  
eventsMP('subid',3,2)  
eventsMP('subid',3,3)  
eventsMP('subid',3,4)  
eventsMP('subid',3,5)  


**Subject Instructions**  
'In this task you'll be watching short animations of characters moving around. There's no task in this one, just focus on paying attention to what's happening and try to stay alert.'  


**Anything weird?**  
If the trigger doesn't take, it's probably because Matlab wasn't restarted after plugging in the scanner cord (general issue with Psychtoolbox exps.)  


**Versions**  


**Just the current one.**  
  
