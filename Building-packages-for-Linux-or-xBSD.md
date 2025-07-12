This is the manual that explains how to properly design packages of TheXTech and games for it targeted for Linux distributions or xBSD operating systems and special notes. Since the version 1.3.7, game packages are no longer required to include their own copy of the engine, and now, you should release the engine runtime package that will depend on architecture and system libraries, and content (game assets packs) packages that will don't rely on architecture and they will depend on the engine package itself.

# Engine runtime package
The engine itself should be built with the mostly all its dependencies being vendored (built in a place as submodules) and statically linked as they were developed and maintained by the same team as engine is developed.
## Static libraries
The list of sub-modules that should be built in the scope of the build of engine itself (all the defaults were specified at the CMake build of engine itself and can be adjusted for various needs).
- The MixerX (a fork of the SDL_mixer v2) should be built in GPL mode with the rest of its codecs enabled (ffmpeg and WavPack are optional, suggested to use the stb-vorbis for OGG Vorbis, mpg123 for MP3 (dr_mp3 is mostly for portable packages), and libFLAC for FLAC (dr_flac is mostly for portable packages)).
- libFreeImageLite (the modified fork of the FreeImage).
- Development version of the libADLMIDI.
- Development version of the libOPNMIDI.
- Development version of the libEDMIDI.
- PGE File Library (developed by TheXTech/Moondust/WohlSoft Team together).
- Modified version of FluidLite.
- Modified Timidity-SDL.
- Modified libModPlug.
- Development version of Game Musics Emu (libGME).
- etc.

## System dependecies
**There are only next libraries should be used from the system as shared-linked:**
- libSDL2 in the condition that system-available SDL2 is newer than 2.0.7 (if system has an older version, you should build the vendored one, using `-DUSE_SYSTEM_SDL2=OFF` CMake flag as SDL2 2.0.7 is the minimum supported version by TheXTech and MixerX).
- libz (Zlib) - basically dependency of the libPNG, and of the GME needed to play VGZ files.
- libpng - the PNG decoder library.
- libjpeg - the JPEG decoder library.
- libfreetype - the TTF font loading and rendering library.
- libogg - the parser/writer of the OGG media container, dependency of libopus and libFLAC.
- libopus - the decoder of the OPUS codec
- libopusfile - the file loader for the OPUS codec.
- libFLAC - (when MixerX is configured to be built with the libFLAC instead of the header-only drflac).
- libvorbis - (when MixerX is configured to be built)
- libWavPack - the codec of the WabPack format.
- ffmpeg (libavformat, libavcodec, libavutil, libswresample, etc.) - for the support of WMA and M4A, **disabled by default**, but can be enabled via CMake build flags.

Suggested name for the package is the `thextech-bin`, it should be used as a name of dependency of content packages for TheXTech.

The example of the CI task to build DEB packages of the engine for various versions of Ubuntu can be found here: https://github.com/TheXTech/TheXTech/blob/main/.github/workflows/ubuntu-deb-ci.yml

## Package structure
**The engine package supposed to have the next content:** (You might want to provide alternate set if needed for the target distribution)
- The executable itself: `/usr/bin/thextech-bin` (usually appears at the CMake build directory at the sub-directory `output/bin` and can be renamed into `thextech-bin` or just built with this name defined by the `-DTHEXTECH_INSTALLER_PACKAGE_NAME="thextech-bin"` CMake argument).
- Engine general Desktop entry (if it gets ran without content, the game selection screen should appear if supported content is installed, or the error message will be shown): `/usr/share/applications/thextech.desktop`. The example of content:
```desktop
[Desktop Entry]
Name=TheXTech
GenericName=TheXTech
Comment=TheXTech Runtime Engine
Encoding=UTF-8
Version=1.0
Type=Application
Terminal=false
Icon=thextech
Exec=thextech @F
X-Purism-FormFactor=Workstation;Mobile;
Categories=Game;
StartupWMClass=thextech
Actions=SpeedRunMode1;SpeedRunMode2;SpeedRunMode3;CompatModeX2;CompatMode13;

[Desktop Action SpeedRunMode1]
Name=Speedrun Mode 1 (Native)
Exec=thextech --speed-run-mode 1 @F

[Desktop Action SpeedRunMode2]
Name=Speedrun Mode 2 (SMBX2)
Exec=thextech --speed-run-mode 2 @F

[Desktop Action SpeedRunMode3]
Name=Speedrun Mode 3 (Strict SMBX 1.3)
Exec=thextech --speed-run-mode 3 @F

[Desktop Action CompatModeX2]
Name=Run in SMBX2 compatibiltiy mode
Exec=thextech --compat-level smbx2 @F

[Desktop Action CompatMode13]
Name=Run in SMBX 1.3 strict compatibiltiy mode
Exec=thextech --compat-level smbx13 @F
```
- License file `/usr/share/doc/thextech/License.TheXTech.txt` (can be taken from the root of the source directory as `LICENSE.txt`, basically it's the `GNU GPLv3`).
- Engine readme `/usr/share/doc/thextech/ReadMe.txt` (Just take the `README.md` file as a base from the root of the source directory).
- Engine's changelog `/usr/share/doc/thextech/changelog.txt` (Copy the `changelog.txt` from the root of the root of the source directory).
- Icons of various sizes `/usr/share/icons/hicolor/XXXxXXX/apps/thextech.png` (where `XXXxXXX` is the size of icon, like `32x32`, `64x64`, `128x128`, etc.) (Just take PNG files from the `resources/icon` directory of the root of the source directory).

# Content packages
Content packages are basically [game assets packages](Game-assets-packages) wrapped to the distribution package for the desired system. They should not depend on the processor architecture, and they should depend on the `thextech-bin` package of the main engine runtime to work. They usually should include their own icons (taken from the `graphics/ui/icon` directory of the source game assets pack) and the Desktop file that launches it via engine.

The collection of templates and example scripts which are used to build official packages for some formats can be found here: https://github.com/TheXTech/thextech-packages/

Suggested name for game packs: `thextech-game-<game-id>`.

## Important licensing note
:warning: Due to the nature of community-sourced content, several game assets packs use non-free assets. You can distribute these game assets packs at your own risk. If you choose to do so, __you should mark them as non-free (Licensing Gray Area)__. Alternatively, you may opt not to distribute any asset packs and allow users themselves to obtain them. The engine will search for asset packs in the user directory (`~/.local/share/TheXTech/assets/`) as well as in system directories (`/usr/share/games/TheXTech/`). In the future there are planned game assets packs to be made with the libre license that can be distributed without any legal risks.

## Versioning
If game assets pack contains no explicit version number, the date of the taken snapshot should be used as a version number. If game assets pack doesn't explicitly declare the minimum version of the engine, set the latest version on a moment of releasing new version of package to be the minimum required version of the `thextech-bin`. Usually, packages designed to work on newer engines too as well as on older, however, some games may use new features of the engine, and therefore, they might to be incompatible.

## Structure of the content package
- The whole content of the game package `/usr/share/games/TheXTech/<game-id>/*` (just a whole content of the assets archive with exception of `.git`, `.gitea`, `.github`, `.gitignore` and `.gitattributes` if the source of content directory is git repository).
- Desktop file that should run the game `/usr/share/applications/thextech-<game-id>.desktop`. The generic template [can be found here](https://github.com/TheXTech/thextech-packages/blob/main/shared/thextech.desktop.in). See example desktop files below.
- User directory compatibility wrapper shell script (only for "Super Mario Bros. X" and "Adventure of Demo" games) `/usr/bin/thextech-<game-id>`, it should be used instead of the main engine executable in order to properly adjust user directory for the updated environment. Old directories will be turned into symbolic links in order to allow old versions of engine keep working. [The template for the compatibility script can be found here](https://github.com/TheXTech/thextech-packages/blob/main/shared/runtime-template.sh.in). Additionally, when such script is included, package should depend on the `zenity` package which allows making of message boxes by bash scripts.
- Icons of the game `/usr/share/icons/hicolor/XXXxXXX/apps/<game-id>.png` (Can be taken from the assets pack's `graphics/ui/icon` directory).

## Templates explained
At the referred [thextech-packages](https://github.com/TheXTech/thextech-packages) repository there are several useful templates that can help to make robust game package. You may want to contribute build scripts for one of new package formats (currently DEB build is available officially that can be re-used for a quick package production, and consoles homebrew specific packages formats).

### Explained variables
At every officially distributed game assets packages you might find the `.gitea/stroy_config.sh` file that contains list of template variables that gets applied to all used templates during the package build. These variables you can find at templates in the next format: `%VARNAME%`.

- **PACKAGENAME** - The unique name of the package that will be shown in the list of installed packages and can be used to install updates, reinstall, or remove. Example: `thextech-game-supergame`.
- **GAMENAME** - The short name of the game package, often matches the value of `GAMEID`. Example: `supergame` (from "The Super Game"). Determines icon installation location.
- **VER** - The package version, suggested to use the date and time of the taken snapshot at the moment of the engine stable release. Example: `$(date +"%Y%m%d%H%M%S")` (The bash code to assign the current date and time as a version).
- **GAMETITLE** - The human-friendly titme of the game that will be used as a name of shortcut in menus. Example: "The Super Game".
- **MAINTAINERNAME** - Put your name and email as a person who created this package and maintains it. Example: `"Hans Müller <hansmuller@example.de>"`.
- **GAMEGENERICNAME** - The Generic name of the Desktop File (will be filled at the `GenericName=` field). Example: `"SUPERGAME"`.
- **GAMEHOMEPAGE** - Put the homepage of the game.
- **GAMECOMMENT** - Brief description of the game. Example: `"The super game made by me with a hard effort! Enjoy it!"`.
- **GAMEID** - The unique identifier of the game package. Example: `supergame` (from "The Super Game"). Should match `pack-id` in `gameinfo.ini`.
- **THEXTECHEXEC** - The name of executable replacement that will be used to launch the game (usually it should never been used until the `HAS_RUNTIME_TEMPLATE` is set to `true`). Primarily used at the Super Mario Bros. X and Adventures of Demo game packages.
- **PACKAGEREPLACES** - The name of old package that this package should replace. Primarily used at the Super Mario Bros. X and Adventures of Demo game packages as they replace packages of the old format.
- **DESKTOPFILENAME** - The filename of the desktop file (without `.desktop` extension of course).
- **HAS_RUNTIME_TEMPLATE** - Boolean, primarily used as a condition in the official build scripts to produce the package that incluses compatibility wrapper or release modern-only that doesn't include any scripts.

To apply these variables, usually need to use the `sed` command in your bash script and list variables that will be applied to the template:
```bash
sed "\
    s|\%VAR1\%|$VAR1|gi; \
    s|\%VAR2\%|$VAR2|gi; \
    s|\%VARXXX\%|$VARXXX|gi; \
    s|\%VARN\%|$VARN|gi; \
    s|\%PACKAGEREPLACES\%|${PACKAGEREPLACES}|gi; \
    " \
    name-of-template.in > name-of-result-file
```
Example (quoted from the [official DEB build script](https://github.com/TheXTech/thextech-packages/blob/main/templates/deb/stroy.sh)):
```bash
DESKTOP_TEMPLATE=thextech.desktop.in
sed "\
s|\%GAMENAME\%|$GAMENAME|gi; \
s|\%GAMETITLE\%|$GAMETITLE|gi; \
s|\%GAMEGENERICNAME\%|$GAMEGENERICNAME|gi; \
s|\%GAMECOMMENT\%|$GAMECOMMENT|gi; \
s|\%GAMEID\%|$GAMEID|gi; \
s|\%THEXTECHEXEC\%|$GAMEEXEC_TEMPLATE|gi; \
" \
${DESKTOP_TEMPLATE} > "${PACKAGENAME}/usr/share/applications/${DESKTOPFILENAME}.desktop"
```

### Example desktop files
The normal (modern) example of fully filled desktop file that doesn't use wrapper scripts and runs the game via engine directly:
```desktop
[Desktop Entry]
Name=A Super X Thing: Prelude To The Stupid
GenericName=ASXT
Comment=A Super Mario Bros. X Thing: Prelude To The Stupid. The version for TheXTech.
Encoding=UTF-8
Version=1.0
Type=Application
Terminal=false
Icon=asxt-ptts
Exec=thextech -c /usr/share/games/TheXTech/asxt-ptts @F
X-Purism-FormFactor=Workstation;Mobile;
Categories=Game;
StartupWMClass=TheXTech
Actions=SpeedRunMode1;SpeedRunMode2;SpeedRunMode3;CompatModeX2;CompatMode13;

[Desktop Action SpeedRunMode1]
Name=Speedrun Mode 1 (Native)
Exec=thextech -c /usr/share/games/TheXTech/asxt-ptts --speed-run-mode 1 @F

[Desktop Action SpeedRunMode2]
Name=Speedrun Mode 2 (SMBX2)
Exec=thextech -c /usr/share/games/TheXTech/asxt-ptts --speed-run-mode 2 @F

[Desktop Action SpeedRunMode3]
Name=Speedrun Mode 3 (Strict SMBX 1.3)
Exec=thextech -c /usr/share/games/TheXTech/asxt-ptts --speed-run-mode 3 @F

[Desktop Action CompatModeX2]
Name=Run in SMBX2 compatibiltiy mode
Exec=thextech -c /usr/share/games/TheXTech/asxt-ptts --compat-level smbx2 @F

[Desktop Action CompatMode13]
Name=Run in SMBX 1.3 strict compatibiltiy mode
Exec=thextech -c /usr/share/games/TheXTech/asxt-ptts --compat-level smbx13 @F
```

And the second example that includes old user directory compatibility wrapper (for SMBX and Adventures of Demo formerly released as monolithic packages that needs an update of the user directories at the user's HOME. The wrapper shell script should be included into such packages):
```desktop
[Desktop Entry]
Name=Adventures of Demo
GenericName=AOD
Comment=This is a small game based on the TheXTech engine with the A2XT content pack made by the Talkhaus community (visit their forum here https://talkhaus.raocow.com). It`s a remix of old SMBX episodes such as "The Invasion 1", brought to the A2XT universe!
Encoding=UTF-8
Version=1.0
Type=Application
Terminal=false
Icon=aod
Exec=thextech-aod @F
X-Purism-FormFactor=Workstation;Mobile;
Categories=Game;
StartupWMClass=TheXTech
Actions=SpeedRunMode1;SpeedRunMode2;SpeedRunMode3;CompatModeX2;CompatMode13;

[Desktop Action SpeedRunMode1]
Name=Speedrun Mode 1 (Native)
Exec=thextech-aod --speed-run-mode 1 @F

[Desktop Action SpeedRunMode2]
Name=Speedrun Mode 2 (SMBX2)
Exec=thextech-aod --speed-run-mode 2 @F

[Desktop Action SpeedRunMode3]
Name=Speedrun Mode 3 (Strict SMBX 1.3)
Exec=thextech-aod --speed-run-mode 3 @F

[Desktop Action CompatModeX2]
Name=Run in SMBX2 compatibiltiy mode
Exec=thextech-aod --compat-level smbx2 @F

[Desktop Action CompatMode13]
Name=Run in SMBX 1.3 strict compatibiltiy mode
Exec=thextech-aod --compat-level smbx13 @F
```
