# Running game on Wii U
You can run a game using a [hacked Wii U hardware](https://wiiu.hacks.guide/), or an emulator (such as CEMU) to play the Wii U version of the game.

# Running on hardware
- Download both Wii U runtime (a [stable](https://wohlsoft.ru/projects/TheXTech/#links) or [in-development](Fresh-devel-builds#nintendo-wii-u) version) and the **[game assets packages](Game-assets-packages)**.
- At root of your SD card, create the **/wiiu/TheXTech/assets/** directory.
- Unpack the content of **Assets** archive into any subdirectory of the **/wiiu/TheXTech/assets/** directory. A subdirectory is used in order to support multiple asset packs being installed at once.
- Confirm that `gameinfo.ini` exists under your assets subdirectory (eg, `/wiiu/TheXTech/assets/aod/gameinfo.ini` should exist).
- Unpack the **Wii U runtime** archive into the **wiiu/apps** directory at your SD card root, so, the structure should look:
```
/wiiu/apps/
   +--/thextech-wiiu/
        +--changelog.txt
        +--icon.png
        +--License.TheXTech.txt
        +--meta.xml
        +--README.md
        +--thextech.rpx
        +--thextech.wuhb
```
- Try to run the game via the **Homebrew Launcher** or on the Wii U Menu screen if run via **Aroma**.

# Running on emulators
- Download both Wii U runtime (a [stable](https://wohlsoft.ru/projects/TheXTech/#links) or [in-development](Fresh-devel-builds#nintendo-wii-u) version) and the **[game assets packages](Game-assets-packages)**.
- At the directory linked as an SD card, create the **/wiiu/TheXTech/assets/** directory.
- Unpack the content of **Assets** archive into any subdirectory of the **/wiiu/TheXTech/assets/** directory. A subdirectory is used in order to support multiple asset packs being installed at once.
- Confirm that `gameinfo.ini` exists under your assets subdirectory (eg, `/wiiu/TheXTech/assets/aod/gameinfo.ini` should exist).
- Unpack the **Wii U runtime** into any convenient directory.
- Try to open the **thextech.rpx** file from the Wii U runtime directory via the emulator. You may need to set interpreter mode of Cemu due to incompatibility with the JIT compiler used by Cemu.


# Extra directories
During use of the game, there are next directories at **/wiiu/TheXTech/** directory will be created:
- **logs** - Debug logs of the game. Once you get any troubles with the game, please attach one of these log files to the bug report.
- **settings** - Settings of the game:
  - **[settings/thextech.ini](thextech.ini---Fix-startup-issues)** - Setup of the game. You should not need to edit it directly.
  - **settings/controls.ini** - Setup of game controls: all key bindings and game controller buttons setup were saved here.
  - **settings/gamesaves** - The storage of game saves: all saved games appears here. However, if you moved an old episode with game save files presented (such as `save1.sav`, `save2.sav`, `save3.sav`), they will be imported by the game, however, updated gamesaves will appear at the new storage at the **settings/gamesave** directory, keeping the episode directory clear.
- **gameplay-records** - Recorded gameplays demos: when you enable the recording of gameplay in the settings, every attempt to play a level will create a new replay file that you can open by the game and see the full playthrough. In some cases, these replays can help to reproduce various bugs that happen very rare.
- **worlds** - Install your own episodes here. Separated by asset pack (eg, install a world for A2XT to `/wiiu/TheXTech/worlds/a2xt/Superb Demo Sisters`).
