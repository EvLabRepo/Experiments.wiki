**Person to contact with questions : Brianna Pritchett, bpritche or Zach Mineroff, zmineroff**  


**Brief description**  
what is it for? Looking to see whether our language regions care about violations of number or sequence  
Time (minutes): 6 min  
Time (TR): 180  
How many sessions? (Include minimum and maximum if applicable):  
3 runs of each hab/stim combination, 12 runs total  


**Location**  
Franklin: Shared/ev/ArtificialGrammar/musiCol_viols  


**Parameter explanation**  
Matlab>  musiCol_viols('<<subjID>subjID>', <<runi>runi>, <stim_type>, <hab_type>)  
 - subjID  = subject ID (any)  
 - runi  = run number  
 - stim_type  = 1 (tones) or 2 (colors)  
 - hab_type  = 1 (xxxx) or 2 (xxxy)  


**Typical order of function calls**  
 Example:  
 musiCol_viols ('<<subjID>subjID>', 1, 1, 1)  
 musiCol_viols ('<<subjID>subjID>', 2, 2, 2)  
 musiCol_viols ('<<subjID>subjID>', 3, 1, 2)  
 musiCol_viols ('<<subjID>subjID>', 4, 2, 1)  
 and so on  


**Subject Instructions**  
'In this experiment you will see or hear a series of sequences. Each run will be either audio or visual. If it's audio, you will hear a number of short beep sequences. Please look at the fixation cross in the center and pay close attention. If it's visual, you will see a series of colors flash across the screen. Please pay close attention to these colors as they come by really quickly. There is no task.'  


**Anything weird?**  
The stimuli are really fast (often less than 0.1s), so it's literally blink-and-you'll-miss-it. Make sure the subjects understand that they should pay really really close attention and maybe even only blink between sequences.  


**Science time!**  
This is an attempt to replicate and extend Wang et al, 2015, published in Current Biology, which claims that human and macaque brains both represent numerical and sequence patterns.  
  
