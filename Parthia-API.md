Parthia contains many prepackaged functions.

tecConfigGeyserWindows<br>
configures tecGeyserWindows, a table that contains geyers containers
Usage is:
tecConfigGeyserWindows(true) if you would like the table to be cleared and loaded fresh.
tecConfigGeyserWindows(false) if you would like to load changes made in tecConfigGeyserWindows to the tecGeyserWindows table.

tecConfigGeyserWindows is a config function. Meaning it is intended to config something for other function(s).
Config functions require direct manipulation.
to edit tecConfigGeyserWindows I provided premade code in the area labeled COPY BELOW and COPY ABOVE

replace:
GUIframeLocation = "bottomright"| with the location you would like your window to appear in GUIframe
yourGeyserContainer.GUIframeName = "appears on GUIframe tabs"| with a name to show on tabs
yourGyserContainer with the full name of the geyser container you have made
Using "all" or "All" as a GUIFrameName may cause issues.
  
  COPY BELOW do not copy this line.
  if tecSettings.useGUIframe then --if using GUIframe UI manager
    --locations are: "top" "topleft" "topright" "bottom" "bottomleft" "bottomright"
    yourGeyserContainer.GUIframeLocation = "bottomright"  --were windows should appear in GUIframe
    yourGeyserContainer.GUIframeName = "appears on GUIframe tabs" --Will appears on tabs in GUIframe
  end --if .useGUIframe then
  --Create a reference of your geyser container in the tecGeyserWindows table
  --if it does not already exist.
  if not tecGeyserWindows.newContainerName then tecGeyserWindows.newContainerName = yourGeyserContainer end
  COPY ABOVE do not copy this line.