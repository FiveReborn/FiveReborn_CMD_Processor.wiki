# Functions

There are several functions available, although some of them are just used as callbacks for command related things such as preventing commands from being executed if a player is not logged in, etc.

Below is a list of available functions:

+ chatCommandEntered(fullcommand [string])
+ ProcessedCMD(source, command)
+ OnPlayerCommandProcessed(source, rawcmdname, SuccessCode)
+ OnPlayerPreProcessCMD(source, command)
+ isCMDExcludedForPlayer(source, cmdName)
+ excludeCMDForPlayer(source, cmdFunc)
+ unloadExcludedCMDSForPlayer(source)
+ parseInput(specifiers, args)
