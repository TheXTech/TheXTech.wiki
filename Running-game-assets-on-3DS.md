# Running game on 3DS
You can run a game using a [hacked 3DS hardware](https://3ds.hacks.guide/), or an emulator (such as Azahar) to play the 3DS version of the game.

# Running on hardware
- Download both 3DSX (a [stable](https://wohlsoft.ru/projects/TheXTech/#links) or [in-development](Fresh-devel-builds#nintendo-3ds) version) and the **[game assets packages](Game-assets-packages)**.
- At root of your SD card, create the **/3ds/TheXTech/** directory.
- Depending on the type of assets (generic or romfs package with content optimized for 3DS), installation methods are different:
  - If it's a non-converted assets, unpack the content of **Assets** archive into a subdirectory of **/3ds/TheXTech/assets/**.
  - If it's a romfs package, copy the **.romfs** file from the Assets archive into the **/3ds/TheXTech/** directory.
- Place the **3DSX** file into the 3ds directory at your SD card root.
- Try to run the game via the **Homebrew Launcher**.


# Running on emulators
- Download both 3DSX (a [stable](https://wohlsoft.ru/projects/TheXTech/#links) or [in-development](Fresh-devel-builds#nintendo-3ds) version) and the **[game assets packages](Game-assets-packages)**.
- At the directory linked as an SD card, create the **/3ds/TheXTech/** directory.
- Depending on the type of assets (generic or romfs package with content optimized for 3DS), installation methods are different:
  - If it's a non-converted assets, unpack the content of **Assets** archive into a subdirectory of **/3ds/TheXTech/assets/**.
  - If it's a romfs package, copy the **.romfs** file from the Assets archive into the **/3ds/TheXTech/** directory.
- Place the **3DSX** file into any convenient directory.
- Try to open the **3DSX** file via the emulator.


# Converting game assets into optimised form
In order to improve the general performance on 3DS, you are required to convert the game assets package (and custom episodes) into the optimized format that 3DS could load quickly. You can follow this manual on [how to convert the game assets package](Building-for-3DS#asset-conversion) into optimized format. You are required to download the TheXTech source code package as it contains necessary helper scripts for the process.

Following the v1.3.7 release, a tool called **XTConvert** will be released as a part of the Moondust Maintainer package. This will make asset pack conversion significantly easier.

# Extra directories
During use of the game, the following directories under **/3ds/TheXTech/** will be created:
- **logs** - Debug logs of the game. Once you get any troubles with the game, please attach one of these log files to the bug report.
- **settings** - Settings of the game:
  - **[settings/thextech.ini](thextech.ini---Fix-startup-issues)** - Setup of the game. You should not need to edit it directly on 3DS.
  - **settings/controls.ini** - Setup of game controls: all key bindings and game controller buttons setup were saved here.
  - **settings/gamesaves** - The storage of game saves: all saved games appears here. However, if you moved an old episode with game save files presented (such as `save1.sav`, `save2.sav`, `save3.sav`), they will be imported by the game, however, updated gamesaves will appear at the new storage at the **settings/gamesave** directory, keeping the episode directory clear.
- **gameplay-records** - Recorded gameplays demos: when you enable the recording of gameplay in the settings, every attempt to play a level will create a new replay file that you can open by the game and see the full playthrough. In some cases, these replays can help to reproduce various bugs that happen very rare.
- **worlds** - A location to install custom episodes. Separated by asset pack.
- **battle** - A location to store custom battle levels. Separated by asset pack.
