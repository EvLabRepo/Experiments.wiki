**aka spatialFIN/gridEXP**  


**Brief description**  
It's the multiple demand localizer! Participants see grids with a few boxes filled in and have to mentally 'add' them together, then respond by choosing between two alternatives. All participants take this, ergo repeat participants may already have it.  
NOTE:  There is a separate version of this for aphasic subjects. See the MDLoc_aphasic page for details on that.  


**Time: 7.5 minutes/224 IPS (long!)**  
How many sessions? Better to run 2, 1 if rushed.  


**Location**  
DAX: /Users/Shared/Experiments/ev/0_LOCALIZERS/grid_MDloc  
Franklin: cd /Users/Shared/ev/0_LOCALIZERS/grid_MDloc/  


**Command & Counterbalancing**  
In the terminal (Python)  
python gridExp.py SUBJID VERSION FEEDBACK NUMBER COUNTER  
- SUBJID  = subject ID (any)  
- VERSION  = version (1 - 4; use 4 for non-aphasic subjects)  
- FEEDBACK  = subject receives feedback after each trial (y or n)  
- NUMBER  = run number (1 or 2)  
- COUNTER  = counterbalance (1 or 2)  


**You don't need to put the subid in quotes! For counterbalancing, use (-n1 -c1) and (-n2 -c2)**  


**Typical order of function   calls:**  
1st run:  python gridExp.py SUBJID  
2nd run:  python gridExp.py SUBJID  

**Example**

python gridEXP.py -s FED_20190712a_3T2 -v4 -fy -n1 -c1


**Subject Instructions**  
'In this experiment, you will see a 4x3 grid of squares on the screen. These squares will light up in blue (one or two at a time) in some order. Then you will be shown two grids side-by-side, each with a pattern of blue squares. Your task is to choose which pattern corresponds to the sequence you just saw. Press button 1 to choose the grid on the left and button 2 to choose the one on the right. You will be given feedback after every trial. It's designed to be very difficult so don't worry if you are getting some of them wrong, the important thing is to focus on doing the task and try as hard as you can.'  


**Versions**  
- Current version is called MDloc_SpatWM in the Subject spreadsheet. What other, older, versions should we use vs. run a new localizer on the participant?  
- On the server it's often called spatialFIN.  
