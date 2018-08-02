**language localizer**  


**Brief description**  
This task localizes a subject's language regions :) All participants should get this scan by default. (Ergo, repeat subjects probably already have a previous langloc scan.) Note: there is a version of this experiment specifically intended for aphasic subjects. Please refer to LangLoc_aphasic.  


**Time: 6 minutes (179 TR)**  
Needs 2 runs  


**Location**  
Franklin: Users/Shared/ev/0_LOCALIZERS/EvLab_main_langloc


**Command & Counterbalancing**  
Runs in MATLAB  
evlab_langloc_2conds('<<subjID>subjID>', <<set>set>, <<run>run>)  
- subjID  = subject ID (any)  
- set = 1 - 5, depending on i) whether the subject has been scanned on this task before, and ii) how many times they've been scanned. e.g. If a subject has been scanned twice, they should have seen sets 1 and then 2, so should be shown set 3 in their current session.
- run  = run number (1 or 2)  


**Typical order of function calls**  
1st run:  evlab_langloc_2conds('<<subjID>subjID>', 1, 1)  
2nd run:  evlab_langloc_2conds('<<subjID>subjID>', 1, 2)  


**Subject Instructions**  
'You'll see series of sentences, and nonwords. Your job is just to pay attention and read the words you see, and don't be too stressed out if the words seem to go by quickly. At the end of each sentence you'll see a picture of a hand pressing a button, and you should press button number 1 each time, this is just to help you stay alert.'  


**Versions**  
Current version is called LangLocAug2017_everySess in the Subjects sheet  
