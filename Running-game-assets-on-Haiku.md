# Running game on Haiku operating system
This [Haiku](https://haiku-os.org) operation system on a momemnt of this article written, is in Beta state and it gets sometimes updated. The prebuilt release of TheXTech on this moment is available only for the x86_64 architecture and if you want to build it for the i386 architecture, please follow [this building manual](Building-on-Haiku).

# Before to start
- [Download the stable HPKG package](https://wohlsoft.ru/projects/TheXTech/) of the game from the official page and install it, or [build the game from the sources](Building-on-Haiku).
- **Download one of the [archives of the game assets package itself](Game-assets-packages)**.

## Preparing the game
- Open the downloaded 7z archive of the game using the Extractor tool.
- In the "Where to unpack" field, type the "`/boot/home/config/settings/TheXTech/assets/<game-id>`" (please replace the `<game-id>` with the name of the archive, for example `aod`, `smbx`, `lowser`, etc. depending on the game name that you downloaded).
- Press the "Extract" button and wait when archive gets unpacked.
- If you want, you can install multiple different games from the catalogue, you will be able to select a game from the menu on launch, or open the game selection menu by holding the "DROP" button while staying at the Main Menu.
### Adding custom episodes
You can add custom episodes to installed game if you open the `config/settings/TheXTech/` directory at your home directory, and navigate the `worlds` sub-directory (or create it if it doesn't exist). Then, inside create the directory named by the Game ID (for the SMBX it's the "smbx", for Adventures of Demo it's "aod", etc.). Unpack your episodes into their own sub-directories inside this directory.

## Running the game
Once all stuff is ready, to start the game, run the "TheXTech" application via the applications menu if you installed the game from the HPGK pacakge, or run the `output/bin/thextech` executable from the build directory if you built the game from the source code.

## Extra directories
During use of the game, there are next directories will be created:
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
