There are several functions available, although some of them are just used as callbacks for command related things such as preventing commands from being executed if a player is not logged in, etc.

| Function Name | Type | Arguments | Returns |
| ------------- |:-------------:| -----:|-----:|
| chatCommandEntered      | callback | (string) fullcommand | N/A |
| ProcessedCMD      | callback |   (int) source, (string) command | N/A |
| OnPlayerCommandProcessed | callback |    (int) source, (string) rawcmdname, (int) SuccessCode | N/A |
| OnPlayerPreProcessCMD | callback  |    (int) source, (string) command | 1 to allow the command to process |
| isCMDExcludedForPlayer  | function   |    (int) source, (string) cmdName | Boolean |
| excludeCMDForPlayer | function  |   (int) source, (string) cmdFunc | N/A |
| unloadExcludedCMDSForPlayer | function  |   (int) source | N/A |
| parseInput | function  |    (string) specifiers, (table) args | Boolean |


***


**Brief explanation on what some functions do**

+ **chatCommandEntered:** Gets executed when a command is entered to later start processing the command.
+ **ProcessedCMD:** Is the function that is responsible for executing the command and returning one of the success codes which are:  _CMD_EXIT_CODE_PREPROC_NOT_ALLOWED, CMD_EXIT_CODE_SUCCESS_.
+ **parseInput:** This function can be used to validate the parameters that were sent to the command, it basically acts as a sscanf except that it doesn't output anything at the moment, it's just used for validation. Returns greater than 0 if everything matches, false if not.
+ **unloadExcludedCMDSForPlayer:** Unloads commands that may have been excluded for a player before.
+ **excludeCMDForPlayer:** Excludes a command for a player.
+ **isCMDExcludedForPlayer:** Checks if a command is excluded and returns true if it is.