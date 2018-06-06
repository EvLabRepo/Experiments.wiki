**Person to contact with questions : Brianna Pritchett, bpritche**  


**Brief description  
what is it for? Checking out how production is influenced by frequency manipulation.  
Time (minutes): 2:12  
Time (TR): 66  
How many sessions? 3  


**Location  
Franklin: /Users/Shared/ev/LF_PROD_nameread  
(it's compatible with DAX, just not there yet)  


**Parameter explanation  
Matlab>  LF_PROD_nameread('<<subjID>subjID>', <<runNum>runNum>, <<condOrder>condOrder>, <task_str>, <<randSeed>randSeed>)  
- subjID  = subject ID (any)  
- runNum  = run number  
- condOrder  = condition ordering (1 or 2)  
- task_str  = task name ('name' or 'read'). Importantly, each subject will see 'name' or 'read',  but not both  
- randSeed  = any positive integer. Used to seed the random number generator, allows us to recreate presentation order.  


**Typical order of function calls**  
Example:  
1st run:  LF_PROD_nameread('<<subjID>subjID>', 1, 2, 'name', 42)  
2nd run:  
LF_PROD_nameread('<<subjID>subjID>', 2, 1, 'name', 43)  


**3rd run:  


**LF_PROD_nameread('<<subjID>subjID>', 3, 2, 'name', 44)**  




**Subject Instructions  
Name: "Look at the images as they pop up on screen, and name them out loud immediately after you identify them. Try to keep your head as still as possible."  
Read: "Look at the words as they pop up on screen, and read them out loud. Try to keep your head as still as possible."  


**It may be worth noting that this goes by quickly - each trial is 1.2 seconds, and they only see the cue for 0.5 seconds of that. So, they shouldn't hesitate!**  
user-1528228418  


























****  
