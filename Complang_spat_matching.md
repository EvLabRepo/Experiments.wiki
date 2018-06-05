**similar to complang_shapes**  
Person to contact with questions : Brianna Pritchett, bpritche  


**Brief description**  
what is it for? Similar to complang_shapes - testing human similarity judgments. People see 4 images ("characters") at the same time, then a sentence, then an image depicting those characters. They have to decide whether the sentence matches the later image.  
Time (minutes): 5:10  
Time (TR): 155  
How many sessions? Every sentence is shown during every run, but we want as many reps as possible.  


**Location**  
Franklin: /Users/Shared/ev/complang_origsents  
This uses tables, which aren't available on the version of Matlab used on DAX (tables require MATLAB version > R2013b)  


**Parameter explanation**  
Matlab>  complang_spat_matching('<<subjID>subjID>', <run_num>, <rand_seed>)  
- subjID  = subject ID (any string, 'debug' makes it run 10x faster than normal)  
- run_num  = run number (any int)  
- rand_seed  = any number, {ield{  


**Typical order of function calls**  
Example:  
1st run:  complang_spat_matching('<<subjID>subjID>', 1, 201)  
2nd run:  complang_spat_matching ('<<subjID>subjID>', 2, 202)  
And so on.  


**Subject Instructions**  
'In this experiment, you'll have to match images to sentences. Before each sentence, you will see four 'characters' - for instance, an old man, an old woman, a happy man, and a happy woman. Then you'll see the sentence, with two of these characters, for instance: 'an old man in front of a happy woman'. Then you'll see an image, and you have to decide whether image matches the sentence.'  


**Science time!**  
See science time for complang_shapes!  
