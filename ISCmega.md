**Person to contact with questions : Alexander Paunov (alexander.paunov@gmail.com)**  


**Brief description**  
Timing depends on condition used  
- church: 185 (370 sec)  
- cloud: 175 (350 sec)  
- shapes: 145 (401 sec)  
- ice: 173 (346 sec)  
- kal: 174 (348 sec)  
- elvis: 158 (316 sec)  
- dinner: 187 (374 sec)  
- lisbon: 163 (326 sec)  
- flute: 172 (343 sec)  
- day: 138 (276 sec)  
- tree: 213 (425 sec)  
- jeanne: 175 (349 sec)  


**Needs at least one run for each condition. You can repeat conditions if desired.**  


*****Subject should fill out the {ield{  


**Location**  
e.g. Dax: /Users/Shared/Experiments/ev/ISCmega  


**Parameter explanation**  
Matlab>  ISCmega_asd('<<subjID>subjID>', '<<condition>condition>')  
- subjID  = subject ID (any)  
- condition  = one of  
- church (visual - Mr. Bean at church)  
- cloud (visual - Partly cloudy)  
- shapes (visual - Circle, triangle, and square)  
- ice (visual - Glaciers)  
- kal (visual - Colorful visual patterns)  
- elvis (auditory - Elvis haircut story)  
- dinner (auditory - God, is my husband a homo? clip)  
- lisbon (auditory - diaglogue in a foreign language)  
- flute (auditory - Paganini's Caprice no. 24 for flute)  
- day (auditory - story of someone's day through sound effects)  
- tree (auditory - info about trees)  
- jeanne (auditory - a conversation between two people)  


**Typical order of function calls**  
Example:  
ISCmega_asd('FED_20160106a_3T2', 'lisbon')  


**Subject Instructions**  
'Either pay attention to the short movies without sound or listen closely to the sounds we play you.'  
(After the scan, have the subject fill out the {ield{  


**Anything weird?**  
There are two scripts in the folder currently. One is ISCmega.m and the other is ISCmega_asd.m. They are the same, except ISCmega_asd.m also has the 'jeanne' and 'tree' conditions.  
