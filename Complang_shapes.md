**Person to contact with questions : Brianna Pritchett, bpritche**  


**Brief description**  
what is it for? Testing human similarity judgments! People have to quickly judge whether a sentence and an image are the same.  
Time (minutes): 8:18  
Time (TR): 249  
How many sessions? (Include minimum and maximum if applicable)  
Each stimulus shown once during each run. So - absolute minimum: 2, maximum: 10.  


**Location**  
Franklin: /Users/shared/ev/complang_shapes  
This uses tables, which aren't supported on the version of MATLAB that lives on DAX.  


**Parameter explanation**  
Matlab>  complang_shapes('<<subjID>subjID>', <<runNum>runNum>, [rand_seed])  
- subjID  = subject ID (any)  
- runNum  = run number (between 1 and 10, any number over 10 will wrap back around, i.e. run 11 will be the same as run 1)  
- rand_seed  = (optional) random seed for this participant. If it's not provided for the participant's first run, the program will stop and ask the user for a rand_seed to use.  


**Typical order of function calls**  
1st run:  complang_shapes ('<<subjID>subjID>', 1, 42)  
2nd run:  complang_shapes ('<<subjID>subjID>', 2)  
3rd run:  complang_shapes ('<<subjID>subjID>', 3)  
4th run:  complang_shapes ('<<subjID>subjID>', 4)  


**And so on, to 10!**  




**Subject Instructions**  
'In this experiment, you'll have to match images to sentences. So, you'll see a sentence appear on the screen, and then a few seconds later you'll see an image. Press 1 if the sentence and image match, and 2 otherwise.'  


**Anything weird?**  
The first run takes two inputs (other than the subject ID), and the subsequent runs  can  take two inputs but only require one.  


**Science time!**  
This is a semi-replication of Gershman & Tenenbaum's paper ({ield{  
({ield{  
