**Brief description**  
246 seconds (4:06)  
IPS: 123  


**Location**  
Wallace: Shared/ev/SEM_RSVP  


**Parameter explanation**  
Terminal:  
First do (only once per subject)  
python create_run.py  
<enter subject ID>  


**Then do**  
Terminal  
python pictures_words.py -s subjID -r run -c order  
 - subjID  = subject ID (any)  
 - run  = run number (1 - 4)  
- order =counterbalance (1 - 4)  


**Typical order of function calls**  
 Example:  
 set up files:  python create_run.py  




** 1st run:  python pictures_words.py -s subjID -r 1 -c 1**  


** 2nd run:  python pictures_words.py -s subjID -r 2 -c 2**  


**3rd run:  python pictures_words.py -s subjID -r 3 -c 3**  
4th run:   python pictures_words.py -s subjID -r 4 -c 4  




**Subject Instructions**  
- You'll see a series of pictures or words flash on the screen  
- Then you'll need to do one of 2 tasks  
- 1: Determine whether there was an outlier in the set  
- o  Ex: if you see 4 pictures of fruit and then a wrench, you would say yes, but if they were all pics of clothing, say no  
- 2: determine whether one of the pictures/words was blurry  
- It will tell you which task to do before each block  
- For both tasks  
- o  Button1 Yes  
- o  Button2 No  
- Reminder that the task moves very quickly and you only have a short time to respond  
  
