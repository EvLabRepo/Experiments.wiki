
 Function call: MorphoProd(subjID, list, order, run)
                eg. MorphoProd('test', 1, 1, 1)

 RUNTIME: 240s per run 
           (we repeat this 5x with 5 different orders so the whole thing is about 20mins long)

 Inputs:
   -subjID: string of subject ID (eg. 'subj01')
   -list:   1-4, subset of materials to use
   -run:    any positive integer, for naming purposes.  should be a number
               1-5 because there are 5 orders.  so update this run after
               each order. 
   -order: 1-120, indicates the presentation of the optseq orders. all
   possible combinations of 1,2,3,4,5.  Use the same order for all 5 runs.
 
 Output: 
   - a mat lab file that is a strcut i think?

 2019-28-03: created (leo zekelman - zekelman@gmail.com)
             Though a good chunk of this is stolen from EventsRev.m and SameDiffSents.m by
                * Zach Mineroff - zmineroff@gmail.com