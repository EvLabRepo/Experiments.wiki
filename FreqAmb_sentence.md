**Brief description**  
IPS: 138  
Runtime: 276 seconds (4:36)  
5 runs if possible  


**Location**  
Franklin: Shared/ev/FreqAmb_sentence  


**Parameter explanation**  
Function call: FreqAmb_sentence(subjectID, list, run, order, randSeed)  
Inputs:  
-subjID: string of subject ID (eg. 'subj01')  
MUST BE THE SAME FOR ALL RUNS  


**-list: 1-2, subset of materials to use**  
MUST BE THE SAME FOR ALL RUNS  


**-run: 1-5, run number**  
MUST START WITH 1 AND INCREMENT BY 1  


**-order: 1-4, condition order**  


**-randSeed: any positive integer, seeds the random number generator**  


**Typical order of function calls**  
Example:  
1st run:   
2nd run:   
3rd run: FreqAmb_sentence(subjectID, 2, 3, 1, 94)  
4th run:FreqAmb_sentence(subjectID, 2, 4, 2, 95)  




**Subject Instructions**  
Subjects should be instructed to read the sentences silently to themselves as they appear on the screen. They should also press button 1 whenever they see a hand icon appear on the screen.  
