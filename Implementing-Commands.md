# Implementing Commands

Adding commands to your server is pretty much a very simple task, once you've everything setup, just go to the lua script where you wish to add your command and implement it. Here's an example:

```lua
function CMD_testcmd(source, args, help)
	if help then
		TriggerClientEvent('chatMessage', source, '', { 0, 0, 0 }, 'Test command.')
	end
	local arguments = argsToLocals(args)
	if parseInput("fffsd", arguments) then --simply makes sure all the entered arguments are valid
		local x, y, z, name, money = table.unpack(arguments)
		TriggerClientEvent('chatMessage', source, '', { 0, 255, 0 }, 'Successful: ' .. x .. ' ' .. y .. ' ' .. z .. ' ' .. name .. ' ' .. money)
	else
		TriggerClientEvent('chatMessage', source, '', { 255, 0, 0 }, 'Error.')
	end
end
```

**Command related functions should always start with "CMD_", which must only be used for commands**. Each command consists of three arguments, source being the playerid / client id, args being a table / array containing the input string after the command (converted to an array of course) and help being a bool, if help is true, help about the command can be displayed as shown in the function. If you want to stop the function from executing, just return 1 inside the "help" condition statement.

**argsToLocals** will check if one of the arguments in the table is null and if so it will return nil (null), although this shouldn't ever happen.

**parseInput** will check the entire table and will determine if the elements in the table match the specifiers, specifiers in this case being "fffsd".

**Specifier types:**
* f: Float
* d: Double
* i: Integer
* s: String

Please note that there's no difference between Float, Double and Integer in lua. They're all treated as numbers but to prevent confusion you may want to stick to the specifiers. They're there for ease of use.

**table.unpack** is simply used to unpack the table and turn each value of the table into a variable for later usage.

And that's pretty much it for commands.