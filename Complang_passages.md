**passages experiment**  
Person to contact with questions : Brianna Pritchett, bpritche  


**Brief description**  
This is for our lovely experiment with IARPA, where we're looking to see whether we can decode concepts from brain activity. It's not super exciting, they just read a series of 3- or 4-sentence passages.  


**Time:  There are three versions of this experiment, with different run times:**  
- Versions 1, 2: 226 (7:32)  
- Version 3: 148 (4:56) for the first 5 runs, 152 (5:04) for the last 3  
How many sessions?  
- Versions 1, 3: It takes 8 runs to present everything once  
- Version 2: It takes 4 runs to present everything once, so ideally 8 runs so everything can be presented twice.  


**Location**  
DAX: /Users/Shared/Experiments/ev/complang_passages  


**Parameter explanation**  
complang_passages(subjID, subjNum, run, version, sitename)  
- subjID  = subject ID if 'debug', moves 10x faster and doesn't wait for trigger, if 'test' moves at normal speed but doesn't wait for trigger  
- subjNum : For the random number generator. Just make sure it's unique for each subject and session.  
- run : 1-8  
- version: 1-3  
- Version 1: 96 concepts, 8 runs to present everything once.  
- Version 2: 48 concepts, 4 runs to present everything once. (Versions 1 and 2 have the same length runs)  
- Version 3: 72 concepts, 8 runs to present everything once.  
- sitename : for us it will always be 'MIT'. Can also be 'Princeton'  


**Typical order of function calls**  
complang_passages(subjID, subjNum, 42, 1, version, 'MIT')  
complang_passages(subjID, subjNum, 42, 2, version, 'MIT')  
complang_passages(subjID, subjNum, 42, 3, version, 'MIT')  


**complang_passages(subjID, subjNum, 42, 4, version, 'MIT')**  


**complang_passages(subjID, subjNum, 42, 5, version, 'MIT')**  


**complang_passages(subjID, subjNum, 42, 6, version, 'MIT')**  


**complang_passages(subjID, subjNum, 42, 7, version, 'MIT')**  


**complang_passages(subjID, subjNum, 42, 8, version, 'MIT')**  












**Subject Instructions**  
'This experiment is pretty simple. There is no task, just read each passage as it comes up on the screen and think about its meaning.'  
