# Running game on Windows
To run any game on Windows, you need to mix content of two archives in the same directory: the plain engine package for Windows, and the game assets package. In result, you will get a fully portable copy of the game that you can put on your USB stick and take between different computers. Or you can use the multi-game mode using the shared engine runtime by unpacking game packs into special dedicated `assets` directory and you will select every game on engine's startup.

# Before to start
- **You will need to have a [7-zip archivator](https://www.7-zip.org/)** being installed to unpack 7z archives.
- **Download the archive of the game engine itself**, you will need to download the **Plain runtime** edition (the [stable](https://wohlsoft.ru/projects/TheXTech/#links), or the [in-development](Fresh-devel-builds#windows) version). Depending on your processor and type of opeating system, you should download the build compatible with your processor.
  - **For ARM64 platform**, you also required to download and install the [compatible VC runtime](https://builds.wohlsoft.ru/win-arm/VC_redist.arm64.exe).
- **Download one of the [archives of the game assets package itself](Game-assets-packages)**.

## Preparing the game
- Create an empty directory at any convenient place (for example, `C:\Games\<Name of game>\`, later referred as **game directory**).
- Unpack content of the **game assets archive** into the **game directory**.
- Note: for an installation with multiple asset packs, you may unpack each of them into its own subdirectory of `<game directory>\assets\`. Then you can choose an asset pack when starting a game, and your system settings will be shared between asset packs. For a portable installation, make sure that you copy `thextech.ini` from one of your asset packs into the **game directory** itself.
- Open the **engine archive** and unpack all content of the `thextech-bin` sub-directory inside the archive into the **game directory**. It's possible that some text files may conflict: you can easily rename them.

## Running the game
- Once all stuff is ready, to start the game, run the `thextech-win64.exe`, `thextech-win32.exe` or `thextech-arm64.exe` executable (the name depends on what type of build you downloaded).
- You can create a shortcut or open any [compatible](Level-and-episode-comaptibility) LVL, LVLX, WLD, or WLDX files via the game executable (Use the "Open with..." menu, or drag and dropping the file to the executable of the game through the Explorer) to play them directly.
- As an icon for your shortcut, you can use an ICO file from the `graphics/ui/icon` sub-directory at the **game directory**.

## Extra directories
During use of the game, there are next directories will be created:
- **logs** - Debug logs of the game. Once you get any troubles with the game, please attach one of these log files to the bug report.
- **screenshots** - Screenshots taken via the game itself using `F12` key.
- **gif-recordings** - Recorded GIF animations via the game itself using `F11` key.
- **settings** - Settings of the game:
  - **[settings/thextech.ini](thextech.ini---Fix-startup-issues)** - Setup of the game. You can edit it via notepad to debug issues running the game.
  - **settings/controls.ini** - Setup of game controls: all key bindings and game controller buttons setup were saved here.
  - **settings/gamesaves** - The storage of game saves: all saved games appears here. However, if you moved an old episode with game save files presented (such as `save1.sav`, `save2.sav`, `save3.sav`), they will be imported by the game, however, updated gamesaves will appear at the new storage at the **settings/gamesave** directory, keeping the episode directory clear.
- **gameplay-records** - Recorded gameplays demos: when you enable the recording of gameplay in the settings, every attempt to play a level will create a new replay file that you can open by the game and see the full playthrough. In some cases, these replays can help to reproduce various bugs that happen very rare.
- **worlds/<pack-id>** - If you installed your assets into the `assets/` subdirectory, separate worlds folders for each asset pack will be present here, and you can install episodes to them separately.
