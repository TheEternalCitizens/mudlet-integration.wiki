# Open Source
Parthia is fully open source. View all source code by clicking `Toolbox` `Script Editor` or pressing `ctrl+E` keys
# Login
```lua 
--use bool checks to control user input.
--Use this when you do not know what will be entered but DO know a trigger that will
--occur before the command that will be sent.
function controlInput(_, tecPassword) 
  if tecPasswordEntry then --if password entry is set, we expect a password.
  	tecPasswordEntry = false --set this if check to false to it doesn't occur every input.
    --Log into the game. md5.sumhexa converts user ID and password to md5 hash.
    sendAll("USER " .. tecUsername:lower() .. "\n", "SECRET NONE", "HASH "
  	 .. md5.sumhexa(tecUsername:lower() .. tecPassword .. "NONE") .. "\n", false)
    tecUsername = nil --Clear out the username.
    clearCmdLine() --clear password from command input bar.
    denyCurrentSend() --Deny the origional command, in this case the password.
    
    --clear the password off the screen.
    local tecMainLastLine = (getLastLineNumber("main") - 1)
    moveCursor(1,tecMainLastLine) --Move cursor to second from the newest line in main console
    selectString(tecPassword,1) --Select the password in main.
    replace("") --Replaced the selected password with.
    deselect() --Don't forget your deselects!
    pecho("Password Entered\n")
    
    tecPassword = nil --Just in case, lets make certain the password is cleared out.
    command = nil --
	end --tecPasswordEntry
end --function tecPasswordPrompt```
Password is accepted by a script named `controlInput(_, command)`
# Look for key loggers
