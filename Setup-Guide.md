# Setup Guide:

Setting up the command processor is pretty simple. All you do once you download or clone the repository is extract the contents into the root directory of your FiveReborn folder. ~~_The command processor will replace your chat resource in **resources\\[system]\\chat** so make sure you back up anything you may fear losing before replacing_.~~

#Resource file:

In your main resource file (named __resource.lua) inside your custom server resource folder add server/server_commands.lua and client/client_commands.lua to the list so the lua scripts get loaded upon server startup. Also make sure the server folder path matches the one on the list, otherwise the script won't load.

#Ready to go!

That's pretty much it, you should be able to write commands now, check the wiki ([Implementing Commands](https://github.com/FiveReborn/FiveReborn_CMD_Processor/wiki/Implementing-Commands)) for information on how to do that.