## Timing
IPS = 132 for TR = 2
4 min 24 s

## Function Call
### AliceVidLoc('<subjID>', '<foreignCondition>', <list>, <run>, <condition>, <randseed>)
* <subjID> is a string that must be consistent across runs.
* <list> is an integer (either 1 or 2) that must be consistent across runs
* <run> is an integer (either 1 or 2) that must increment (1 then 2)
* <condition> is an integer that increments with <run> (1 then 2)
* <randseed> is an nonnegative integer (between 1 and a very large number) which seeds the random aspects of the script, using a specific randseed allows for replication of random outputs.


## Example Runs
AliceVidLoc('<subjID>', 1, 1, 1, 383)
AliceVidLoc('<subjID>', 1, 2, 2, 384)
AliceVidLoc('<subjID>', 2, 1, 1, 385)