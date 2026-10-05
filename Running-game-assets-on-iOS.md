# Running games on iOS
Running games on iOS has a different way than at other systems: you have to install one game engine application globally and you need to place content into the application's sandbox using the data cable or using the Files application on iOS versions where it is available. In addition, since this game engine does not has the official codesigning certificate ordered from the Apple, it's only way to install the game using the Sideloading method (and have to reinstall the game engine application every 7 days) or install on jailbroken devices.

## Before to start
- You are required to have a computer (PC or Mac) in order to install the application itself and supply initial pack of the content.
- Once you install the application to the device, you probably want to install the archivator program like the **[iZip](https://apps.apple.com/gb/app/izip-zip-unzip-unrar/id413971331)** (iOS 15 and newer only) if you want to download and unpack custom content (extra game packs and episodes) doing everything on the iPhone/iPad itself.
- **Download and install the compatible IPA for iOS of the game engine itself**, you will need to download the **Plain runtime** edition (the [stable](https://wohlsoft.ru/projects/TheXTech/#links), or the [in-development](https://github.com/TheXTech/TheXTech/wiki/Fresh-devel-builds#ios) version). The installation of the game engine itself is described at the [dedicated manual](Install-runtime-to-iOS-or-tvOS) since this describes installation of the cntent.
- **Download one of the [archives of the game assets package itself](Game-assets-packages)** on your computer.

## Preparing the game
- Once you installed the game engine application, plug your iPhone/iPad device to your computer and navigate to the "Documents" MTP device, and you will see the list of sandbox directories, and you need the "**TheXTech**" one.
- At the "TheXTech" directory if it's empty, manually create the "assets" sub-directory. **Note:** If you do that on the macOS, you should make the directory somewhere also, fill it and then drag and drop it to the application's sandbox. It's because Finder limits actions done with the content inside application sandboxes. Otherwise, you can fix these placement mistakes on the device itself using the Files application.
- Unpack the downloaded Game archive and move the content into the "TheXTech/assets" directory on your device and make sure the content is placed at its own sub-directory with any name.

## Running the game
- Launch the TheXTech game from the main screen, and the game should start the work or report about missing assets if you placed the game at the wrong directory.
- If you unpacked more than one game packs, you will see the game selection screen.
- Don't forget that Sideloaded applications at non-jailbroken devices require you to reinstall them every 7 days, that's a limitation of free developer Apple accounts.

## Extra directories
During use of the game, there are next directories will be created at the sandbox:
- **logs** - Debug logs of the game. Once you get any troubles with the game, please attach one of these log files to the bug report.
- **screenshots** - Screenshots taken via the game itself using `F12` key. These are separated by asset pack.
- **gif-recordings** - Recorded GIF animations via the game itself using `F11` key. These are separated by asset pack.
- **settings** - Settings of the game:
  - **[settings/thextech.ini](thextech.ini---Fix-startup-issues)** - Setup of the game. You can edit it via notepad to debug issues launching the game.
  - **settings/controls.ini** - Setup of game controls: all key bindings and game controller buttons setup were saved here.
  - **settings/gamesaves** - The storage of game saves: all saved games appears here. However, if you moved an old episode with game save files presented (such as `save1.sav`, `save2.sav`, `save3.sav`), they will be imported by the game, however, updated gamesaves will appear at the new storage at the **settings/gamesave** directory, keeping the episode directory clear.
- **gameplay-records** - Recorded gameplays demos: when you enable the recording of gameplay in the settings, every attempt to play a level will create a new replay file that you can open by the game and see the full playthrough. In some cases, these replays can help to reproduce various bugs that happen very rare. These are separated by asset pack.
- **assets** - This is a directory for you to install new asset packs to.
- **worlds** - This is a directory for you to install new episodes to. They are separated by asset pack.
- **battle** - This is a directory for you to install new battle levels to. They are separated by asset pack.
