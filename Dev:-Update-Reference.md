Automated Updates.
While the update process is very mutable, it is not very easy to understand. 

tecUpdate.config() creates variables needed for updates. Update process is intentional self contained.
Within that function are serveral variables. We will cover:<br>
tecUpdate.download_path is the URL of the release of Parthia this person is using. Intended so beta testers can have their own release.<br>
tecUpdate.version WITH an s at the end, is the version of Parthia currently in use.<br>
tecUpdate.versions contains a full list of parthia versions. This is used only to easily create a file tecClientVersions.lua to upload to tecUpdate.download. It does this with Functions tecUpdate.saveVersions() that is called by alias, `tecclient save versions`<br>
tecUpdate.scriptNames names of all packages we want to download from tecUpdate.download .xml or .mpackage files. This list also gets uploaded to tecUpdate.download file name: tecClientScriptNames.lua. This also has a funtion to easly create its file: tecUpdate.saveScriptNames() which is called via alias `tecclient save script names`<br>

Update process<br>
tecUpdate.checkVersion() downloads tecClientVersions.lua.<br>
check_version() Is called when tecClientVersions.lua via event tecUpdate.eventHandler(event, ...) when is done downloading. If tecUpdate.version does not match the last version listed in the table that is loaded from tecClientVersions.lua an update is needed. User is prompted to update.<br>
If user runs the update command: tecclient update it runs: tecUpdate.downloadScriptsNames() it downloads tecClientScriptNames.lua<br>
loadScriptsNames() is called via event tecUpdate.eventHandler(event, ...) when tecClientScriptNames.lua is done downloading. It loads the files within tecClientScriptNames.lua into tecUpdate.scriptNames. It than calls tecUpdate.updateVersion()<br>
tecUpdate.updateVersion() loops through the files in tecUpdate.scriptNames downloading them all.<br>
update_version() is called via event tecUpdate.eventHandler(event, ...) when the last file is in tecUpdate.scriptNames has been downloaded. Using uninstallPackage() it uninstalls each package in tecUpdate.scriptNames, than installs the new one with installPackage().<br>