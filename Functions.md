# Functions

There are several functions available, although some of them are just used as callbacks for command related things such as preventing commands from being executed if a player is not logged in, etc.

| Function Name | Type | Arguments |
| ------------- |:-------------:| -----:|
| chatCommandEntered      | callback | (string) fullcommand |
| ProcessedCMD      | callback |   (int) source, (string) command |
| OnPlayerCommandProcessed | callback |    (int) source, (string) rawcmdname, (int) SuccessCode |
| OnPlayerPreProcessCMD | callback  |    (int) source, (string) command |
| isCMDExcludedForPlayer  | function   |    (int) source, (string) cmdName |
| excludeCMDForPlayer | function  |   (int) source, (string) cmdFunc |
| unloadExcludedCMDSForPlayer | function  |   (int) source |
| parseInput | function  |    (string) specifiers, (table) args |