When publishing a release the tag needs to match the GitUpdate.localVersion variable in the most recent release.
Parthia knows an update is available when GitUpdate.localVersion does not match the most recent release in github. It than prompts the player to update.

If a player has enabled beta testing instead if GitUpdate.localVersion does not match the most recent release or prerelease it prompts the player to update. It will install which ever was release most recently release or prerelease


An example of creating a beta release: ![beta release example](https://user-images.githubusercontent.com/54369722/74899676-9edb4e00-536b-11ea-9c0b-a8923377688f.png)

Once we have fully tested our beta release to make it available to everyone, not just beta testers edit the release. Uncheck `This is a pre-release` and click update release. Now everyone will get prompted to receive this update.
Don't forget that the code is only in the branch chosen while creating the release. You will need to create a pull request out of your branch to merge your changes into the master branch. Allowing other people to create a branch from master that includes your new code.
![Publish non beta release](https://user-images.githubusercontent.com/54369722/74940371-5188cc00-53bf-11ea-9466-91b39ee829e9.png)