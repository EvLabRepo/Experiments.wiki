 
 **Function call:** 
     MorphoProd_2(subjID, list, order, run)

 **Example call:**

       MorphoProd_2('FED_20060625a_3T2', 4, 15, 1)

       MorphoProd_2('FED_20060625a_3T2', 4, 15, 2)
     
       MorphoProd_2('FED_20060625a_3T2', 4, 15, 3)
     
       MorphoProd_2('FED_20060625a_3T2', 4, 15, 4)
     
       MorphoProd_2('FED_20060625a_3T2', 4, 15, 5)

 **List of subjects run:**
    [MorphoProd_Subjects](https://docs.google.com/spreadsheets/d/1LiddZ73bKHsyGnE6N9WxERulQbmR02v3rJNBkeQcdS8/edit?usp=sharing)

 **Runtime:** 240s/run, 5 runs, 20mins long total.  IPS = 120 (for TR = 2).

 **Inputs:**
   * **subjID:** string of subject ID (eg. 'subj01')
   * **list:**   1-4, subset of materials to use
   * **order:** 1-120, indicates the presentation of the optseq orders (i.e. all
          possible combinations of 1,2,3,4,5).  Use the same order for all runs for a given subject.
   * **run:**  any positive integer, for naming purposes.  should be a number
          1-5 because there are 5 orders.  so update this run after
          each order. Always start with run 1.
 
 **Instructions:** 
    This is a sentence completion and when necessary a grammar correction task, where you will say the correct version of the word following the preamble.  You are to read the preamble to yourself and say the correct version target word out loud.  Please try to move your mouth as little as possible when saying the target word, please mumble or whisper the target word.  About half of the time, you will have to *correct* the target word by either adding or subtracting an 's'.  Please always say the correct version of the target word.

    Examples:
      a) Everyday the boy - runs -
      b) The girl ate three - apple - 

      For a) the preamble is "Everyday the boy" and the target word is "runs".  You would want to mumble the word "runs".

      For b) the preamble is "The girl ate three" and the target word is "apple." Since apple should actually be plural in this case, you would want to say "apples".  

 **Question after first run:** 
 How are you doing?  Are you mumbling or whispering and correcting when necessary the target word only?