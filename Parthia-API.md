Parthia contains many prepackaged functions.

## pecho<br>
display message to screen and send to tts system parthia talk.
Usage `pecho(message, talkOnly, forceSpeech)`
`message` string variable is the message to display and talk.
`talkOnly` boolean variable, if true a message will not display to screen. They will only be spoken by the tts system parthia talk.
`forceSpeech` will for talk even if parthia talk is disabled. Intended for use with `parthia talk thoughts` and `parthia talk speech` commands.
This function uses [cecho()](https://wiki.mudlet.org/w/Manual:UI_Functions#cecho) to display message to screen. Supports all its color tags.

## pechoLink<br>
display clickable message to screen and send to tts system parthia talk.
Usage `pechoLink(message, command, hint, bool)` where
`message` string variable, is the message to display and talk.
`command` string variable, lua code to run when the echoLink is clicked
`hint` string variable, tooltip hint that appears when the mouse. hovers over the echoLink.
`bool` OPTIONAL boolean needs to always be true. mudlet reference is  `requires argument for the colouring to work.` pechoLink always assumes true and will set it accordingly. This exists to easy convert cechoLink function calls to pechoLink.
This function  uses [cechoLink()](https://wiki.mudlet.org/w/Manual:UI_Functions#cechoLink) to show a clickable image to screen. Supports all its color tags.

## UIManagerRegisterWindow<br>
Registers a geyser window to be managed with UIManager.<br>
Usage `UIManagerRegisterWindow(geyserContainer, displayToScreen)`, where geyserContainer is a geyser container you have made. displayToScreen is if you would like progress and events displayed to the player.<br>
For a geyser container to be controlled with UIManager it has to first be registered. This registration has to occur at startup. A good place would be to put it at the bottom of the script that creates the geyser container you want managed. A managed window is NOT enabled by default.<br>

## UIManagerEnableWindow<br>
Enable and show a window to display. This can also be done with command `display window enable "nameofyourwindow"`.<br>

## UIManagerGUIframeThemes<br>
This is a config function. It creates layout themes. These themes are controlled with `display layout themeName`<br>
Usage requires copying a template table and pasting it into a dedicated area within UIManagerGUIframeThemes. Within the `UIManagerGUIframeThemes(displayToScreen)` script you will see detailed instructions on how to do this.<br>
This function exists because the only other method to create themes would be to save them to file. TEC is not able to send files over telnet.<br>

## getPercentOfMainWindow<br>
Usage getPercentOfMainWindow(percent) returns a percent of the width and height of the main window.<br>
Example of usage: `thirdMainWidth, thirdMainHeight = getPercentOfMainWindow(33)`.<br>
This function is intended to be used within `UIManagerGUIframeThemes`.

## GetUIManager<br>
Returns the name of the UI Manager currently in use.<br>
Supported UI Managers are: "GUIframe" and "none".<br>
This function exists so code can be written that is UI manager specific.<br>

## UIManagerShowWindow<br>
Controls what geyser objects show in the current UI manager.<br>
It's primary purpose is to add and remove windows without making the change permanent. Mainly this is needed so windows can be added to a UI manager on startup without permanently enabling that window.<br>
If a window has been disable with `display disable windowName` it will not appear when tecSetGeyserUIObjects(windowName,true) is run. It needs to be enabled to add the window to a UI manager.<br>
As a second function, this command allows developers to add and remove windows without the concern of permanently enabling or disabling them.<br>
You must first add a geyser object to tecGeyserWindows table. To add a geyser object to the tecGeyserWindows table refer to: tecAddToUIManager function.<br>
tecSetGeyserUIObjects is used in the `display remove` and `display add` aliases.<br>
tecSetGeyserUIObjects("all", true) automatically runs at the end of scripts. In script "Post Initilization".<br>
<b>Usage:</b><br>
tecSetGeyserUIObjects(objectName, mode, displayToScreen)<br>
objectName type is string. The name of the geyser object or "all" for all managed windows.<br>
Mode true, if you would like to add the geyser object the current UI manager.<br>
mode false, if you would like to remove the geyser object from the current UT manager.<br>
displayToScreen is true if you would like the player to see these additions or removals.<br>

## parthiaFileList(path)<br>
returns a table containing files in a directory
returns false if no files found.
Will NOT return directories 
<b>Usage:</b><br>
```
local fileTable = parthiaFileList(getMudletHomeDir()..[[/imgs/tabs]])
if fileTable then
  for _, imageTypeValue in pairs(tecSettings.images) do
    --loop through images
  end --for pairs(tecSettings.images)
else --no files were found
  pecho("No files were found it "..getMudletHomeDir()..[[/imgs/tabs]].."\n")
end --if fileTable
```

## parthiasetCharacterTarget(targetName)<br>
Set the target for the <target> filter system and save the target to file.
  Note: This will NOT change TEC target or @mtarg.\
<b>Usage:</b><br>
```parthiasetCharacterTarget("Ugly Bandit")```

## parthiaGetCharacterTarget()<br>
retruns a string. Containing the current know target for the <target> filter system.
<b>Usage:</b><br>
```
if "Ugly bandit" == parthiaGetCharacterTarget() then
  --Response to ugly bandit logic here
end
```