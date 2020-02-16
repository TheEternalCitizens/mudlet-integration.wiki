### Installing

This is step by step series of examples that tell you how to install for linux or MacOS. If you are a using windows please follow the steps at our [Windows installation](https://github.com/TheEternalCitizens/mudlet-integration/wiki/Connect) page.

Install [mudlet](https://www.mudlet.org/download/). Open it up, and add a new profile with `tec.skotos.net` as the host and `6730` as the port. Do not enter a character name and password.

![Screenshot from 2019-10-17 07-30-59](https://user-images.githubusercontent.com/3466499/67005268-38d67580-f0b0-11e9-9660-70ecffb995b7.png)

Click "Offline" rather than "Connect" to load the profile without connecting. Open the "Package manager", which you can find in the "Toolbox" select menu in the toolbar at the top of the screen. "Install" all the `.xml` files in this project's `src/` directory which can be found [here](https://github.com/TheEternalCitizens/mudlet-integration/tree/master/src). Install `src/imgs.mpackage` as well. Do NOT install `send-text-to-all-games.mpackage`

![Screenshot from 2019-10-31 18-10-17](https://user-images.githubusercontent.com/54369722/74606862-ee86f480-50a1-11ea-9451-fa22941fb3fd.png)

From this point on, you should be ready to tinker! Click "Connect" to connect to the game, and it will prompt you for your username and password. To edit some source code, open one of the files that you just installed -- for example, by clicking the "Scripts" button. Any changes you make here will be written back to your file system when you click "Save Profile". From here, you can use git to contribute your changes to this repository.

![Screenshot from 2019-10-31 18-20-21](https://user-images.githubusercontent.com/3466499/67990077-2b220380-fc0b-11e9-913d-79bee6ecc008.png)