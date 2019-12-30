Parthia contains many prepackaged functions.

<b><u>tecSetGeyserUIObjects</b></u><br>
Controls what geyser objects show in the current UI manager.<br>
It's primary purpose is to add and remove windows without making the change permanent. Mainly this is needed so windows can be added to a UI manager on startup without permanently enabling that window.<br>
If a window has been disable with `display disable windowName` it will not appear when tecSetGeyserUIObjects(windowName,true) is run. It needs to be enabled to add the window to a UI manager.<br>
As a second function, this command allows developers to add and remove windows without the concern of permanently enabling or disabling them.<br>
You must first add a geyser object to tecGeyserWindows table. To add a geyser object to the tecGeyserWindows table refer to: tecAddToUIManager function.<br>
tecSetGeyserUIObjects is used in the "display remove" and "display add" aliases.<br>
tecSetGeyserUIObjects("all", true) automatically runs at the end of scripts. In script "Post Initilization".<br>
<b>Usage:</b><br>
tecSetGeyserUIObjects(objectName, mode, displayToScreen)<br>
objectName type is string. The name of the geyser object or "all" for all managed windows.<br>
Mode true, if you would like to add the geyser object the current UI manager.<br>
mode false, if you would like to remove the geyser object from the current UT manager.<br>
displayToScreen is true if you would like the player to see these additions or removals.<br>