**Brief description**  
TIMING - WITHOUT FOREIGN CONDITION  
Trial blocks: 12 (18 seconds each)  
Fixation blocks: 4 (12 seconds each)  
Total runtime: 264 seconds (4:24)  
IPS for TR=2: 132  


**TIMING - WITH FOREIGN CONDITION**  
Trial blocks: 12 (18 seconds each)  
Fixation blocks: 3 (12 seconds each)  
Total runtime: 252 seconds (4:12)  
IPS for TR=2: 126  


**Location**  
Franklin: Shared/ev/0_LOCALIZERS/AliceLocalizer/  


**Function Call**  
MATLAB: AliceLocalizer(subjectID, mainLanguage, foreignLanguage, list, run, conditionOrder, randSeed)  


**- subjectID**  
type: string (any)  
A unique subject ID. Must be the same across runs for a subject.  


**- mainLanguage**  
type: string (any language that is set up in the stimuli directory)  
The primary language you want to test. This language will be presented in both 'intact' and 'degraded' versions.  


**- foreignLangauge**  
type: string (any language that is set up in the stimuli directory)  
Langauge you want to use for the foreign condition. If you do not want to include the foreign condition, set this equal to ''  


**- list**  
type: integer (1 or 2)  
Specifies the subset of materials to use. This input (along with subjectID, mainLanguage, and foreignLangauge) must be the same'a0across runs for a subject.  


**- run**  
type: integer (1 or 2 if not using the foreign language condition, 1, 2, or 3 if using the foreign language condition)  
The run number. You must do run 1 first.  


**- conditionOrder**  
type: integer (1 or 2 if not using the foreign language condition, 1, 2, or 3 if using the foreign language condition)  
Specifies the condition block ordering.  


**- randSeed**  
type: integer (any positive integer)  
Seeds the random number generator. It's only required on the first run. If you use the same randSeed, list, and conditionOrder for two'a0subjects, the same materials will be presented in the same order for those subjects.  




**Typical order of function calls**  
3-condition version (with foreign language)  
AliceLocalizer('test01', 'Russian', 'Afrikaans', 1, 1, 1, 123)  
AliceLocalizer('test01', 'Russian', 'Afrikaans', 1, 2, 2, 123)  
AliceLocalizer('test01', 'Russian', 'Afrikaans', 1, 3, 3, 123)  


**2-condition version (without foreign language)**  
AliceLocalizer('test01', 'Russian', '', 1, 1, 1, 123)  
AliceLocalizer('test01', 'Russian', '', 1, 2, 2, 123)  


**Subject Instructions**  
You will hear passages from Alice in Wonderland. They will be played in your native language, a foreign language, or in a scrambled way. In any case, pay close attention to what you are listening to. Note that at the beginning, middle, and end, there will be periods of silence, so don't worry if you don't hear anything at certain times during the scan.  
