### Installing

This is step by step series of examples that tell you how to install for linux or MacOS. If you are a using windows please follow the steps at our [Windows installation](https://github.com/TheEternalCitizens/mudlet-integration/wiki/Connect) page.

Install [mudlet](https://www.mudlet.org/download/). Open it up, and add a new profile with `game.eternalcitygame.com` as the host and `6730` as the port. Do not enter a character name and password.

![Screenshot from 2019-10-17 07-30-59](https://user-images.githubusercontent.com/3466499/67005268-38d67580-f0b0-11e9-9660-70ecffb995b7.png)

Click "Offline" rather than "Connect" to load the profile without connecting. Open the "Package manager", which you can find in the "Toolbox" select menu in the toolbar at the top of the screen. "Install" all the `.xml` files in this project's `src/` directory which can be found [here](https://github.com/TheEternalCitizens/mudlet-integration/tree/develop/src). Install `src/imgs.mpackage` as well. Do NOT install `send-text-to-all-games.mpackage`.<br>
If you plan to create player scripts, you will want to also install the .xml packages in [Player Development Folders](https://github.com/TheEternalCitizens/mudlet-integration/tree/develop/PlayerDevFolders).

![Screenshot from 2019-10-31 18-10-17](https://user-images.githubusercontent.com/54369722/74606862-ee86f480-50a1-11ea-9451-fa22941fb3fd.png)

Restart mudlet and connect to `The Eternal City`.<br>
You may be prompted to update. We highly recommend installing updates as they are released.<br><br>
If you do not plan to run multiple connections to `The Eternal City` at one time NO further steps are needed. If you do intend to run multiple concurrent connections to `The Eternal City` and you were NOT prompted to install updates after your first successful login, run `parthia repair`. This will install the `send-text-to-all-games.mpackage` mentioned above while properly removing the version provided by mudlet as a default package that is not compatible with The Eternal City. Preference commands you would like to send to all concurrent connections with `*`.