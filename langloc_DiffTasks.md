PARAMETERS for the command line:

directory on Franklin: /Users/Shared/ev/langloc_DiffTasks_2/


langloc_DiffTasks(<session_ID>, <run_num>, <version_num>, <stim_set>)

or for version 5 (e)

langloc_DiffTasks_V5only(<session_ID>, <run_num>, <version_num>, <stim_set>)

Subject = sessionID
run_num = run number (1-10)
version = task version ('a'-'e')
stim_set = set of sentences / nonwords (1-5)

*Refer to PARAMETER_NOTES in the task directory for version and set parameters



VERSION 1 ('a')
358 secs (179 TRs)
-Hand icon
-Instructions: Press button 1 when you see hand icon at the end of every sentence

VERSION 2 ('b')
406 secs (203 TRs)
-Memory probe in red (any word in the previous sentence)
-Instructions: After each sentence a word will display in red. If this word appeared in the previous sentence, press 1. If not, press 2.

VERSION 3 ('c')
406 secs (203 TRs)
-Memory probe in red (just the 12th (last) word in the previous sentence)
-Instructions: After each sentence a word will display in red. If this word appeared as the final word in the previous sentence, press 1. If not, press 2.

VERSION 4 ('d')
454 secs (227 TRs)
-Compr. questions
-Instructions: For sentence trials, a comprehension question will be presented. If yes, press 1. If no, press 2. For nonword trials, memory probe.

VERSION 5 ('e')
454 secs (227 TRs)
-Length-matched sentences (matched to comprQs)
-Instructions: In this version, you will be reading question-answer pairs and sequences of nonwords. For the question-answer pairs, you will see a question (presented all at once) and then the answer (presented one word at a time). Your task is to read the questions and answers attentively. The nonword sequences will be presented one nonword at a time, and your task is to read them attentively. At the end of each trial, you will see a memory probe in red, and you have to decide whether that probe nonword appeared in the preceding sequence. Press 1 for yes, 2 for now.

OUTPUT = 'langloc_DiffTasks_<subj>_run<#>.mat'
VariableNames = {'Run' 'Version' 'Set' 'Trial' 'Condition' 'Onset' 'Sentence' 'Probe/Question' 'Response' 'RT'}