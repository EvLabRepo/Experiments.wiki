**Brief description**  
It localizes a subject's language regions :) All participants should get this scan by default. (Ergo, repeat subjects probably already have a previous langloc scan.)   


**Time:**  
- 179 TRs (5:58) for 'fast'  
- 208 (6:56) for 'medium'  
- 251 (8:22) for 'slow'  
Needs 2 runs  


**Location**  
DAX:  
FRANKLIN:  


**Command & Counterbalancing**  
Runs in Matlab  
evlab_langloc_2conds_varspeed('<<subjID>subjID>', <<run>run>, <do_rev_order>, <<speed>speed>)  
- subjID  = subject ID (any)  
- run  = run number (1 or 2)  
- do_rev_order  = sets order of stimuli (0 for original; 1 for reverse)  
- speed  = speed of trial ('fast', 'medium', or 'slow')  
If you wish to run this without the button press, you can run the command:  
evlab_langloc_2conds_varspeed_nobuttonpress('<<subjID>subjID>', <<run>run>, <do_rev_order>, <<speed>speed>)  


**Typical order of function calls**  
1st run:  evlab_langloc_2conds_varspeed('<<subjID>subjID>', 1, 0, <<speed>speed>)  
2nd run:  evlab_langloc_2conds_varspeed('<<subjID>subjID>', 2, 0, <<speed>speed>)  


**Subject Instructions**  
'You'll see series of sentences, and nonwords like jabberwocky. Your job is just to pay attention and read the words you see, and don't be too stressed out if the words seem to go by quickly. At the end of each sentence you'll see a picture of a hand pressing a button, and you should press button number 1 each time, this is just to help you stay alert.'  
  
