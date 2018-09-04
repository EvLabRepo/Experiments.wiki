PARAMETERS
Subject = subject name
run = run number (1-8)
version = task version (a-d)
set = set of sentences / nonwords (1-4)


FUNCTION CALL
langloc_DiffTasks(subject, run, version, set, order)
e.g. langloc_DiffTasks('subject123', 1, 'a', 3)
*Refer to PARAMETER_NOTES in the task directory for version and set parameters

VERSION 1: 358 secs (179 TRs)
-Hand icon
-Instructions: Press button 1 when you see hand icon

VERSION 2: 406 secs (203 TRs)
-Memory probe in red (any word in the previous sentence)
-Instructions: After each sentence a word will display in red. If this word appeared in the previous sentence, press 1. If not, press 2.

VERSION 3: 406 secs (203 TRs)
-Memory probe in red (just the 12th (last) word in the previous sentence)
-Instructions: After each sentence a word will display in red. If this word appeared as the final word in the previous sentence, press 1. If not, press 2.

VERSION 4: 454 secs (227 TRs)
-Compr. questions
-Instructions: For sentence trials, a comprehension question will be presented. If yes, press 1. If no, press 2. For nonword trials, memory probe.

VERSION 5: 454 secs (227 TRs)
-Length-matched sentences (matched to comprQs)
-Instructions: For sentence trials, an additional sentence will be presented all at once. If you interpret the sentiment of the sentence as positive, press 1. If negative, press 2. For nonword trials, memory probe.

OUTPUT = 'langloc_DiffTasks_<subj>_run<#>.mat'
VariableNames = {'Run' 'Version' 'Set' 'Trial' 'Condition' 'Onset' 'Sentence' 'Probe/Question' 'Response' 'RT'}