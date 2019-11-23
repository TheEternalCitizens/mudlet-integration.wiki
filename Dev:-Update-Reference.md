# Automated Updates.
While the update process is very mutable, it is not very easy to understand. 

### `tecUpdate.config()` 
`tecUpdate.config()` creates variables needed for updates. Update process is intentionally self contained. Within that function are several variables. We will cover:

* `tecUpdate.download_path` is the URL of the release of Parthia this person is using. Intended so beta testers can have their own release.
* `tecUpdate.version` WITHOUT an s at the end, is the version of Parthia currently in use.
* `tecUpdate.versions` contains a full list of Parthia versions. This is used only to easily create a `tecClientVersions.lua` file to upload to `tecUpdate.download`. It does this with the `tecUpdate.saveVersions()` function that is called by the `tecclient` alias to save versions.
* `tecUpdate.scriptNames` contains names of all packages we want to download from `tecUpdate.download`, `.xml` or `.mpackage` files. This list also gets uploaded to `tecUpdate.download` under the file named `tecClientScriptNames.lua`. This also has a function to easily create the file: `tecUpdate.saveScriptNames()`, which is called via alias `tecclient save script names`.

### Update process
* `tecUpdate.checkVersion()` downloads `tecClientVersions.lua`.
* `check_version()` is called via event `tecUpdate.eventHandler(event, ...)` when `tecClientVersions.lua` is done downloading. If `tecUpdate.version` does not match the last version listed in the table that is loaded from `tecClientVersions.lua`, then an update is needed, and the user will be prompted to update.
* If the user runs the update command `tecclient update`, it runs `tecUpdate.downloadScriptsNames()`, which downloads `tecClientScriptNames.lua`.
* `loadScriptsNames()` is called via event `tecUpdate.eventHandler(event, ...)` when `tecClientScriptNames.lua` is done downloading. It loads the files listed in `tecClientScriptNames.lua` into `tecUpdate.scriptNames`. It than calls `tecUpdate.updateVersion()`.
* `tecUpdate.updateVersion()` loops through the files in `tecUpdate.scriptNames`, downloading them all.
* `update_version()` is called via event `tecUpdate.eventHandler(event, ...)` when the LAST file is in `tecUpdate.scriptNames` has been downloaded. Using `uninstallPackage()`, it uninstalls each package in `tecUpdate.scriptNames`, then installs the new one with `installPackage()`.
* Future additions will be the first item in `tecUpdate.scriptNames`, and will be shown on the screen when user is prompted to update. It will be the description of the update.
* A separate file `installation.xml` is going to be created. It will be in the installation profile that is downloaded via the installer. It will simply call `tecUpdate.downloadScriptsNames()`, then uninstall its own package.