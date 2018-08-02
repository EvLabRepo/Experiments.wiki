**language localizer**  


**Brief description**  
This task localizes a subject's language regions :) All participants should get this scan by default. (Ergo, repeat subjects probably already have a previous langloc scan.) Note: there is a version of this experiment specifically intended for aphasic subjects. Please refer to LangLoc_aphasic.  


**Time: 6 minutes (179 TR)**  
Needs 2 runs  


**Location**  
Franklin: Users/Shared/ev/0_LOCALIZERS/EvLab_main_langloc


**Command & Counterbalancing**  
Runs in MATLAB  
evlab_langloc_2conds('<<subjID>subjID>', <<set>set>, <run>)  
- subjID  = subject ID (any)  
- run  = run number (1 or 2)  
- do_rev_order  = sets order of stimuli (0 for original; 1 for reverse)  
If you wish to run this without the button press task, you can use the command below. All other specifications are the same.  


**evlab_langloc_2conds_nobuttonpress('<<subjID>subjID>', <<run>run>, <do_rev_order>)**  


**Typical order of function calls**  
1st run:  evlab_langloc_2conds('<<subjID>subjID>', 1, 0)  
2nd run:  evlab_langloc_2conds('<<subjID>subjID>', 2, 0)  


**Subject Instructions**  
'You'll see series of sentences, and nonwords. Your job is just to pay attention and read the words you see, and don't be too stressed out if the words seem to go by quickly. At the end of each sentence you'll see a picture of a hand pressing a button, and you should press button number 1 each time, this is just to help you stay alert.'  


**Versions**  
Current version is called mainfrom062013 (Parvizi) in the Subjects sheet  
What other versions are usable if a subject has an older scan?  
- SWNnv also has a 'S-N' contrast. It should be index 4 in the SPM.mat file.  
  
