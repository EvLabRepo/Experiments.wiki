**Person to contact with questions : Brianna Pritchett, bpritche**  


** Brief description**  
 This experiment is super exciting: people look at images, sentences, or word clouds as they pop up on the screen. This is associated with our IARPA experiment: see complang_passages documentation for more detail.  


**Time:  240 TR (8:00)**  
How many sessions?  It takes 2 runs to present every concept once. The code sets up orders for 12 runs. If not all 12 runs can be fit into the scan,  make sure to at least have an even number of runs  so that every stimulus is presented the same number of times.  


** Location**  
 DAX: /Users/Shared/Experiments/ev/IARPA_052015  


** Parameter explanation**  
 complang_paradigms(subjID, subjNum, paradigm, repetition, run, sitename)   
 - subjID  = subject ID  
- subjNum : For the random number generator. Just make sure it's unique for each subject and paradigm  
- paradigm : 1 = sentences, 2 = wordclouds, 3 = images  
- repetition : 1-6  
- run : 1 or 2, 2 runs within each repetition  
 - sitename : for us it will always be 'MIT'  
  
 Typical order of function calls  
 complang_paradigms(subjID, subjNum, paradigm, 1, 1, 'MIT')   
 complang_paradigms(subjID, subjNum, paradigm, 1, 2, 'MIT')   
 complang_paradigms(subjID, subjNum, paradigm, 2, 1, 'MIT')   
 complang_paradigms(subjID, subjNum, paradigm, 2, 2, 'MIT')   
 complang_paradigms(subjID, subjNum, paradigm, 3, 1, 'MIT')   
 complang_paradigms(subjID, subjNum, paradigm, 3, 2, 'MIT')   
.  
.  
.  
 complang_paradigms(subjID, subjNum, paradigm, 6, 1, 'MIT')   
 complang_paradigms(subjID, subjNum, paradigm, 6, 2, 'MIT')   




** Subject Instructions**  
 ' Look at each sentence/image/wordcloud and think about it as it is on the screen .'  


** Anything weird?**  
 It's  very important  that every stimulus is shown equally often. There are 180 concepts, and 90 are shown every run, so make sure that there are an even number of runs.  
