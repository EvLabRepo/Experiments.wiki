**Brief description**  
A localizer that finds regions sensitive to biological motions: this one has a contrast between structure-from-motion dot animations that look like people doing activities, and ones that look like rotating geometric objects.  
Time: 5 minutes/148.5 IPS (yes it is a fraction; set the scanner to 149 IPS)  


**Location**  
e.g. Franklin: Shared/ev/0_LOCALIZERS/BioLoc  


**Command & Counterbalancing**  
In Matlab: bioloc2_evlab('subid',[1:4],1,23452345)  


**The vector is an array of the numbers 1-4 in some order, fixed for a participant**  
The middle parameter is the run number 1 2 3 or 4;  
Final parameter is a random number that should be fixed for a participant.  


**Subject Instructions**  
'In this experiment you're going to be seeing point-light animations of people and objects - so it's just white dots, but the motion will make you think of more specific things & actions. There's a memory task for this one: every once in a while an animation will repeat, and whenever this happens you should press button #1. So for instance if you see the one that looks like a person hitting a baseball bat twice in a row, hit the button. Otherwise just watch the movies and pay attention to what's happening.'  


**Anything weird?**  
It is an odd number of seconds long!  
