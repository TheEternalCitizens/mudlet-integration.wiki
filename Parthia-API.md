Parthia contains many prepackaged functions.

<b><u>tecConfigGeyserWindows</U></b><br>
configures tecGeyserWindows, a table that contains geyers containers. We are gathering this table to allow easy support for multiple UI managers.<br>
tecConfigGeyserWindows(true) is automatically run on startup in the tecSetGeyserUIObjects function.<br>
<b>Usage:</b><br>
tecConfigGeyserWindows(true) if you would like the table to be cleared and loaded fresh.<br>
tecConfigGeyserWindows(false) if you would like to load changes made in tecConfigGeyserWindows to the tecGeyserWindows table.<br>
tecConfigGeyserWindows is a config function. Meaning it is intended to config something for other function(s).<br>
Config functions require you editing them directly.<br>
tecConfigGeyserWindows is located in TEC Client Scripts -> GUI<br>
to edit tecConfigGeyserWindows I provided premade code in tecConfigGeyserWindows it is clearly marked COPY BELOW and COPY ABOVE. The section to paste that code is labeled --PASTE code below this line. The premade code as a reference in tecConfigGeyserWindows on how to properly the copied and pasted code.

<b><u>tecSetGeyserUIObjects</b></u><br>
controls what geyesr objects show in the current UI manager.<br>
You must first add a geyser object to tecGeyserWindows table. To add a geyser object to the tecGeyserWindows table refer to: tecConfigGeyserWindows function.<br>
tecSetGeyserUIObjects is used in the "display remove" and "display add" aliases.<br>
tecSetGeyserUIObjects("all", true) automatically runs at the end of scripts. In script "Post Initilization".<br>
<b>Usage:</b><br>
tecSetGeyserUIObjects(objectName, mode, displayToScreen)<br>
objectName type is string. The name of the geyser object or "all" for all managed windows.<br>
Mode true, if you would like to add the geyser object the current UI manager.<br>
mode false, if you would like to remove the geyser object from the current UT manager.<br>
displayToScreen is true if you would like the player to see these additions or removals.<br>