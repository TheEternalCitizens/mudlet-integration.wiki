### Installing

This is step by step series of examples that tell you how to install for linux or MacOS. If you are a using windows please follow the steps at our [Windows installation](https://github.com/TheEternalCitizens/mudlet-integration/wiki/Connect) page.

Follow the git and github steps outlined [here](./CONTRIBUTING.md#how-to-use-git-and-github).

Install [mudlet](https://www.mudlet.org/download/). Open it up, and add a new profile with `tec.skotos.net` as the host and `6730` as the port. Do not enter a character name and password.

![Screenshot from 2019-10-17 07-30-59](https://user-images.githubusercontent.com/3466499/67005268-38d67580-f0b0-11e9-9660-70ecffb995b7.png)

Click "Offline" rather than "Connect" to load the profile without connecting. Open the "Module manager", which you can find in the "Toolbox" select menu in the toolbar at the top of the screen. "Install" all the `.xml` files in this project's `src/` directory, and set them to priority 1. Install `src/imgs.mpackage` as well, and set it to priority 0.

![Screenshot from 2019-10-31 18-10-17](https://user-images.githubusercontent.com/3466499/67989620-c619de00-fc09-11e9-849f-df91d68e8c6f.png)

From this point on, you should be ready to tinker! Click "Connect" to connect to the game, and it will prompt you for your username and password. To edit some source code, open one of the files that you just installed -- for example, by clicking the "Scripts" button. Any changes you make here will be written back to your file system when you click "Save Profile". From here, you can use git to contribute your changes to this repository.

![Screenshot from 2019-10-31 18-20-21](https://user-images.githubusercontent.com/3466499/67990077-2b220380-fc0b-11e9-913d-79bee6ecc008.png)