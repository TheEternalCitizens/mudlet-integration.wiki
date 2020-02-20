When publishing a release the tag needs to match the GitUpdate.localVersion variable in the most recent release.
Parthia knows an update is available when GitUpdate.localVersion does not match the most recent release in github. It than prompts the player to update.

If a player has enabled beta testing instead if GitUpdate.localVersion does not match the most recent release or prerelease it prompts the player to update. It will install which ever was release most recently release or prerelease


An example of creating a beta release: ![beta release example](https://user-images.githubusercontent.com/54369722/74899676-9edb4e00-536b-11ea-9c0b-a8923377688f.png)