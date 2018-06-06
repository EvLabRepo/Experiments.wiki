**MNM Localizer**  
mnm_e3  


**Brief description**  
IPS: 198  
4 runs if possible, at least 2 runs  


**Location**  
Franklin: Shared/ev/0_LOCALIZERS/MNM  


**Parameter explanation**  
Matlab>  mnm_e3('<<subjID>subjID>', <<sequence>sequence>, <<randSeed>randSeed>, <<run>run>)  
- subjID  = subject ID (any)  
- sequence  = conditions (an array of unique integers between 1 and 4 inclusive)  
- run  = run number (1 - 4)  
- randSeed  = an integer  


**Typical order of function calls**  
Example:  
1st run: mnm_e3  ('<<subjID>subjID>', [1:4], 90, 1)  
2nd run:  mnm_e3 ('<<subjID>subjID>', [1:4], 91, 2)  
3rd run:  mnm_e3 ('<<subjID>subjID>', [1:4], 92, 3)  
4th run:  mnm_e3 ('<<subjID>subjID>', [1:4], 93, 4)  


**Subject Instructions**  
'This experiment is made for kids, so it's pretty fun. You're going to hear the first part of a story, and then a man say 'Does this come next?', and then the second part of the story. Your task is to decide whether it makes sense that the two parts go together. Press 1 for yes and 2 for no. You might hear English stories, pieces of music, or people speaking foreign languages.'  


**Versions**  
Use mnm_e3 (not _e4, _e2, or _e1)  
