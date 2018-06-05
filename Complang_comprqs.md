**similar to complang_shapes**  
Person to contact with questions : Brianna Pritchett, bpritche  


**Brief description**  
what is it for? Similar to complang_shapes - testing human similarity judgments. People see sentences and answer comprehension questions about them.  
Time (minutes): 5:20  
Time (TR): 160  
How many sessions? Six, so they can see all of the comprehension questions.  


**Location**  
Franklin: /Users/Shared/ev/complang_origsents  
This uses tables, which aren't available on the version of Matlab used on DAX (tables require MATLAB version > R2013b)  


**Parameter explanation**  
Matlab>  complang_comprqs('<<subjID>subjID>', <run_num>, <rand_seed>)  
- subjID  = subject ID (any string, 'debug' makes it run 10x faster than normal)  
- run_num  = run number (any int)  
- rand_seed  = any number, {ield{  


**Typical order of function calls**  
Example:  
1st run:  complang_comprqs('<<subjID>subjID>', 1, 201)  
2nd run:  complang_comprqs ('<<subjID>subjID>', 2, 202)  
And so on.  


**Subject Instructions**  
'In this experiment, you'll see a sentence and then a comprehension question. Think as clearly as you can about each sentence, so that you can answer the question quickly and accurately.'  


**Science time!**  
See science time for complang_shapes!  
