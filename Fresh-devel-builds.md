There are links to all in-development and experimental versions for TheXTech engine and games built with it. There are automatical builds based on the latest state of the `main` branch. These builds may contain very new features and bugfixes. Since they are not fully tested, they may also include new bugs. Please report any bugs you notice to us as a GitHub Issue or on one of the Moondust forums or chats.

**Important note:** any new functions that can be found in these builds may be altered at any time; we only attempt to maintain long-term compatibility with content targeting a stable release. **DO NOT DISTRIBUTE (OR RELEASE) EPISODES OR GAME ASSET PACKS REQUIRING A DEVEL BUILD!!**

# Variants of download:
- [Plain runtime engine](#plain-runtime) - Engine only, without resources.
- [Engine + "Adventures of Demo" resources](#adventures-of-demo-game) - A spin-off game from the A2XT universe by [Talkhaus](https://talkhaus.raocow.com).
- [Engine + "Super Mario Bros. X" resources](#super-mario-bros-x-game) - The fan game about Mario, direct continuation of the original SMBX 1.3.

***

# Plain runtime
There are just builds of the engine itself, it has NO game assets at all (i.e. it has no included collection of default graphics, music, sounds, etc.). This package is intended to be used for updates of existing TheXTech-based games, or as a replacement for vanilla SMBX engine at [packed games](How-to-TheXTechize-the-old-game). If you want to download the complete and running game, please look below for "[Adventures of Demo](#adventures-of-demo-game)" or "[Super Mario Bros. X](#super-mario-bros-x-game)": there are complete and working games with all necessary resources being presented.

## Windows
### x86
* [Plain runtime for Windows 64-bit (Modern platforms)](https://builds.wohlsoft.ru/win32/thextech-bin-win64-main.7z)
* [Plain runtime for Windows 32-bit (Legacy platforms)](https://builds.wohlsoft.ru/win32/thextech-bin-win32-main.7z)

### ARM64
* [Plain runtime for Windows ARM64](https://builds.wohlsoft.ru/win-arm/thextech-bin-arm64-main.7z), Requires the [compatible VC runtime](https://builds.wohlsoft.ru/win-arm/VC_redist.arm64.exe) to be installed.

## Linux
There are assemblies built on the Ubuntu system of various versions. They work on other Linux distributions in the condition of libc and OpenGL libraries aren't newer than Ubuntu version used in the build process.

### Portable tar.gz
Unpack at any directory and use with the same way as on Windows

#### x86_64
* [Plain runtime for Generic Linux (Built on Ubuntu 24.04) amd64](https://builds.wohlsoft.ru/ubuntu-24-04/thextech-bin-ubuntu-24-04-amd64-main.tar.gz)
* [Plain runtime for Generic Linux (Built on Ubuntu 22.04) amd64](https://builds.wohlsoft.ru/ubuntu-22-04/thextech-bin-ubuntu-22-04-amd64-main.tar.gz)
* [Plain runtime for Generic Linux (Built on Ubuntu 20.04) amd64](https://builds.wohlsoft.ru/ubuntu-20-04/thextech-bin-ubuntu-20-04-amd64-main.tar.gz)
* [Plain runtime for Generic Linux (Built on Ubuntu 18.04) amd64](https://builds.wohlsoft.ru/ubuntu-18-04/thextech-bin-ubuntu-18-04-amd64-main.tar.gz)
* [Plain runtime for Generic Linux (Built on Ubuntu 16.04) amd64](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-bin-ubuntu-16-04-amd64-main.tar.gz)

#### i386
* [Plain runtime for Generic Linux (Built on Ubuntu 16.04) i386](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-bin-ubuntu-16-04-i386-main.tar.gz)

#### aarch64
* [Plain runtime for Generic Linux (Built on Ubuntu 22.04) aarch64](https://builds.wohlsoft.ru/ubuntu-22-04/thextech-bin-ubuntu-22-04-aarch64-main.tar.gz)
* [Plain runtime for Generic Linux (Built on Ubuntu 20.04) aarch64](https://builds.wohlsoft.ru/ubuntu-20-04/thextech-bin-ubuntu-20-04-aarch64-main.tar.gz)

#### armhf (32-bit ARMv7)
* [Plain runtime for Generic Linux (Built on Ubuntu 20.04) armhf](https://builds.wohlsoft.ru/ubuntu-20-04/thextech-bin-ubuntu-20-04-armhf-main.tar.gz)
* [Plain runtime for Generic Linux (Built on Ubuntu 16.04) armhf](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-bin-ubuntu-16-04-armhf-main.tar.gz)


### DEB-packages
The game will be installed at system, and it will use default user directories to find game assets packs at `~/.local/share/TheXTech/assets/` or install DEB-packed games for TheXTech.

#### x86_64
* [Plain runtime for Debian-based Linux (Built on Ubuntu 24.04) amd64](https://builds.wohlsoft.ru/ubuntu-24-04/thextech-bin-ubuntu-24-04-amd64-main.deb)
* [Plain runtime for Debian-based Linux (Built on Ubuntu 22.04) amd64](https://builds.wohlsoft.ru/ubuntu-22-04/thextech-bin-ubuntu-22-04-amd64-main.deb)
* [Plain runtime for Debian-based Linux (Built on Ubuntu 20.04) amd64](https://builds.wohlsoft.ru/ubuntu-20-04/thextech-bin-ubuntu-20-04-amd64-main.deb)
* [Plain runtime for Debian-based Linux (Built on Ubuntu 18.04) amd64](https://builds.wohlsoft.ru/ubuntu-18-04/thextech-bin-ubuntu-18-04-amd64-main.deb)
* [Plain runtime for Debian-based Linux (Built on Ubuntu 16.04) amd64](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-bin-ubuntu-16-04-amd64-main.deb)

#### i386
* [Plain runtime for Debian-based Linux (Built on Ubuntu 16.04) i386](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-bin-ubuntu-16-04-i386-main.deb)

#### aarch64
* [Plain runtime for Debian-based Linux (Built on Ubuntu 20.04) aarch64](https://builds.wohlsoft.ru/ubuntu-20-04/thextech-bin-ubuntu-20-04-aarch64-main.deb)
* [Plain runtime for Debian-based Linux (Built on Ubuntu 22.04) aarch64](https://builds.wohlsoft.ru/ubuntu-22-04/thextech-bin-ubuntu-22-04-aarch64-main.deb)

#### armhf (32-bit ARMv7)
* [Plain runtime for Debian-based Linux (Built on Ubuntu 20.04) armhf](https://builds.wohlsoft.ru/ubuntu-20-04/thextech-bin-ubuntu-20-04-armhf-main.deb)
* [Plain runtime for Debian-based Linux (Built on Ubuntu 16.04) armhf](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-bin-ubuntu-16-04-armhf-main.deb)


## macOS
This is the simply a template app intended you will make the package of the game by yourself by adding assets into the `Content/Resources/assets` subdirectory at the bundle, and tweaking the `Content/Info.plist` to specify the custom bundle name and the path to a custom icon (ICNS format).
* [The engine runtime for both Intel and Apple Silicon (M1)](https://builds.wohlsoft.ru/macosx/thextech-macos-uni-main.zip)

## Android
* [The engine runtime for Android](https://builds.wohlsoft.ru/android/thextech-android-main.apk) (Minimum supported Android version is 4.1)

To start using this version you are required to download an assets archive to your phone and unpack it into the sub-directory. You can find the assets downloads below: "[Adventures of Demo](#assets-archive)" or "[Super Mario Bros. X](#assets-archive-1)". You may switch between different directories of the game assets from the settings at the launcher screen that allows you to play different games made for TheXTech by the same application.

## PS Vita
* [The engine package for PS Vita](https://builds.wohlsoft.ru/vita/thextech-vita-main.zip)

The game will not work until you will prepare the game root. Please prepare the game root until you will be able to run a game. The game root by default for PS Vita is located at `ux0:data/TheXTech/`. Please create this directory and place your preferred game assets inside that directory before attempting to launch the PS Vita version of the game. See [the installation guide here](https://github.com/TheXTech/TheXTech/wiki/Building-for-PS-Vita#running-and-debugging-a-build).

## Nintendo Wii
* [The engine package for Nintendo Wii](https://builds.wohlsoft.ru/wii/thextech-wii-main.zip)

The game will not work until you prepare the game root on your SD card. You should create the `thextech` directory at root of your SD card, and place content of one of assets archives into it. Please read the "README.md" file (which you can find inside the downloaded archive) on how to prepare the game root and run the game. This game also can be played on the [Dolphin emulator](https://dolphin-emu.org).

## Nintendo Switch
* [The engine package for Nintendo Switch](https://builds.wohlsoft.ru/switch/thextech-switch-main.zip)

The game will not work until you prepare the game root on your SD card. Please read the "README.md" file (which you can find inside the downloaded archive) on how to prepare the game root and run the game. This game also can be played on the [Suyu emulator](https://suyu.dev/) as a homebrew application (which means, it doesn't require you to have the `prod.keys` file; A newer version of Win10 is required to run the emulator).

## Nintendo 3DS
* [The engine package for Nintendo 3DS](https://builds.wohlsoft.ru/3ds/thextech-3ds-main.zip)

The game will not work until you prepare the game root on your SD card. You should create the `3ds/thextech` directory at root of your SD card, and place content of one of assets archives into it. Please read the "README.md" file (which you can find inside the downloaded archive) on how to prepare the game root and run the game. This game also can be played on the [Azahar emulator](https://azahar-emu.org/).

## Nintendo Wii U
* [The engine package for Nintendo Wii U](https://builds.wohlsoft.ru/wiiu/thextech-wiiu-main.zip)

You need to prepare the root on your SD Card in order to run, you should create `wiiu/thextech` folder and place one of your asset pack. In order to play with CEMU, you need latest development version. Right now running with CEMU is buggy, and strongly recommended to attach with the `--force-interpreter` command.

## Note

Consoles (such as Wii, 3DS, etc) are required to be hacked for run.

***

# Adventures of Demo game
A little remix of old SMBX episodes made by Wohlstand with the use of A2XT assets by raocow and his fans at the [Talkhaus](https://talkhaus.raocow.com). [Visit the project page](https://wohlsoft.ru/forum/viewtopic.php?f=94&t=4088).

## Windows x86
The rest of the desktop computers and laptops were based on this processor architecture.
* [Adventures of Demo for Windows 64-bit (Modern platforms)](https://builds.wohlsoft.ru/win32/thextech-adventures-of-demo-win64-main.7z)
* [Adventures of Demo for Windows 32-bit (Legacy platforms)](https://builds.wohlsoft.ru/win32/thextech-adventures-of-demo-win32-main.7z)

## Windows ARM64
There are some tablets running Windows that have the ARM64 processor.
* [Adventures of Demo for Windows ARM64](https://builds.wohlsoft.ru/win-arm/thextech-adventures-of-demo-arm64-main.7z), Requires the [compatible VC runtime](https://builds.wohlsoft.ru/win-arm/VC_redist.arm64.exe) to be installed.

## Linux
There are assemblies built on the Ubuntu system of various versions. They work on other Linux distributions in the condition of libc and OpenGL libraries aren't newer than Ubuntu version used in the build process.

### Portable tar.gz
Unpack at any directory and use with the same way as on Windows

#### x86_64
* [Adventures of Demo for Generic Linux (Built on Ubuntu 16.04) 64-bit x86_64](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-adventures-of-demo-ubuntu-16-04-amd64-main.tar.gz)
* [Adventures of Demo for Generic Linux (Built on Ubuntu 18.04) 64-bit x86_64](https://builds.wohlsoft.ru/ubuntu-18-04/thextech-adventures-of-demo-ubuntu-18-04-amd64-main.tar.gz)
* [Adventures of Demo for Generic Linux (Built on Ubuntu 20.04) 64-bit x86_64](https://builds.wohlsoft.ru/ubuntu-20-04/thextech-adventures-of-demo-ubuntu-20-04-amd64-main.tar.gz)
* [Adventures of Demo for Generic Linux (Built on Ubuntu 22.04) 64-bit x86_64](https://builds.wohlsoft.ru/ubuntu-22-04/thextech-adventures-of-demo-ubuntu-22-04-amd64-main.tar.gz)
* [Adventures of Demo for Generic Linux (Built on Ubuntu 24.04) 64-bit x86_64](https://builds.wohlsoft.ru/ubuntu-24-04/thextech-adventures-of-demo-ubuntu-24-04-amd64-main.tar.gz)

#### i386
* [Adventures of Demo for Generic Linux (Built on Ubuntu 16.04) 32-bit x86](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-adventures-of-demo-ubuntu-16-04-i386-main.tar.gz)

### DEB-packages
The game will be installed at system, default assets will appear at `/usr/share/games/thextech/aod`, and user directory for game saves, custom worlds, logs, screenshots will appear at `~/.thextech-aod` directory.

#### x86_64
* [Adventures of Demo for Debian-like Linux (Built on Ubuntu 16.04) 64-bit x86_64](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-adventures-of-demo-ubuntu-16-04-amd64-main.deb)
* [Adventures of Demo for Debian-like Linux (Built on Ubuntu 18.04) 64-bit x86_64](https://builds.wohlsoft.ru/ubuntu-18-04/thextech-adventures-of-demo-ubuntu-18-04-amd64-main.deb)
* [Adventures of Demo for Debian-like Linux (Built on Ubuntu 20.04) 64-bit x86_64](https://builds.wohlsoft.ru/ubuntu-20-04/thextech-adventures-of-demo-ubuntu-20-04-amd64-main.deb)


#### i386
* [Adventures of Demo for Debian-liek Linux (Built on Ubuntu 16.04) 32-bit x86](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-adventures-of-demo-ubuntu-16-04-i386-main.deb)

### AUR packages
There is an AUR package, maintained by YidaozhanYa. The game will be installed at system, default assets will appear at `/usr/share/games/thextech-aod`, and user directory for game saves, custom worlds, logs, screenshots will appear at `~/.thextech-aod` directory.

```bash
yay -Sua --batchinstall thextech-adventuresofdemo
```


## macOS
There are unsigned packages for macOS, you are required to unlock them at the Gatekeeper manually.
* [Adventures of Demo for both Intel and Apple Silicon (M1)](https://builds.wohlsoft.ru/macosx/thextech-adventures-of-demo-macos-uni-main.dmg)

**Note:** On Apple Silicon (M1) devices, you will need to run the `xattr -rd com.apple.quarantine "Adventures of Demo.app"` from your terminal at the applications directory to get the game work.

## WebAssembly - Emscripten
This is the special version of the game that can work in your browser! Install it on your webserver to enjoy the game. If you want to add custom episodes or customize assets, you should build the game from sources (the manual on how to make that is here: [[Building-on-Emscripten]]).
* [Self-hosted WebAssembly package for Adventures of Demo](https://builds.wohlsoft.ru/webassembly/thextech-adventures-of-demo-webassembly-main.tar.gz)

## Assets archive
This is the archive that contains the game resources for "Adventures of Demo" which you can download with the purpose to play the game on Android, prepare the debug environment for your hacking, produce macOS or Emscripten builds that includes the game resources, or upgrade existing game without touching of the engine.
* [Download the "Adventures of Demo" assets archive](https://wohlsoft.ru/TheXTech/_downloads/thextech-adventure-of-demo-assets-full.7z)

## Android
To get this game to work on Android, you should [download the plain runtime engine](#android) above and the game assets archive you should unpack on your device in order to get the game to work.


***

# Super Mario Bros. X game
The notable fangame about the Mario universe originally developed by Andrew Spinks in 2009'th year and supported up to 2011. From the ported source code of this game the X-Tech engine was made. [Visit the project page](https://wohlsoft.ru/forum/viewtopic.php?f=5&t=3677).

## Windows x86
The rest of the desktop computers and laptops were based on this processor architecture.
* [SMBX for Windows 64-bit (Modern platforms)](https://builds.wohlsoft.ru/win32/thextech-super-mario-bros-x-win64-main.7z)
* [SMBX for Windows 32-bit (Legacy platforms)](https://builds.wohlsoft.ru/win32/thextech-super-mario-bros-x-win32-main.7z)

## Windows ARM64
There are some tablets running Windows that have the ARM64 processor.
* [SMBX for Windows ARM64](https://builds.wohlsoft.ru/win-arm/thextech-super-mario-bros-x-arm64-main.7z), Requires the [compatible VC runtime](https://builds.wohlsoft.ru/win-arm/VC_redist.arm64.exe) to be installed.

## Linux
There are assemblies built on the Ubuntu system of various versions. They work on other Linux distributions in the condition of libc and OpenGL libraries aren't newer than Ubuntu version used in the build process.

### Portable tar.gz
Unpack at any directory and use with the same way as on Windows

#### x86_64
* [SMBX for Generic Linux (Built on Ubuntu 16.04) 64-bit x86](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-super-mario-bros-x-ubuntu-16-04-amd64-main.tar.gz)
* [SMBX for Generic Linux (Built on Ubuntu 18.04) 64-bit x86](https://builds.wohlsoft.ru/ubuntu-18-04/thextech-super-mario-bros-x-ubuntu-18-04-amd64-main.tar.gz)
* [SMBX for Generic Linux (Built on Ubuntu 20.04) 64-bit x86](https://builds.wohlsoft.ru/ubuntu-20-04/thextech-super-mario-bros-x-ubuntu-20-04-amd64-main.tar.gz)

#### Linux i386
* [SMBX for Generic Linux (Built on Ubuntu 16.04) 32-bit x86](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-super-mario-bros-x-ubuntu-16-04-i386-main.tar.gz)

### DEB-packages
The game will be installed at system, default assets will appear at `/usr/share/games/thextech/smbx`, and user directory for game saves, custom worlds, logs, screenshots will appear at `~/.thextech-smbx` directory.

#### x86_64
* [SMBX for Debian-like Linux (Built on Ubuntu 16.04) 64-bit x86](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-super-mario-bros-x-ubuntu-16-04-amd64-main.deb)
* [SMBX for Debian-like Linux (Built on Ubuntu 18.04) 64-bit x86](https://builds.wohlsoft.ru/ubuntu-18-04/thextech-super-mario-bros-x-ubuntu-18-04-amd64-main.deb)
* [SMBX for Debian-like Linux (Built on Ubuntu 20.04) 64-bit x86](https://builds.wohlsoft.ru/ubuntu-20-04/thextech-super-mario-bros-x-ubuntu-20-04-amd64-main.deb)

#### Linux i386
* [SMBX for Debian-like Linux (Built on Ubuntu 16.04) 32-bit x86](https://builds.wohlsoft.ru/ubuntu-16-04/thextech-super-mario-bros-x-ubuntu-16-04-i386-main.deb)

### AUR packages
There is an AUR package, maintained by YidaozhanYa. The game will be installed at system, default assets will appear at `/usr/share/games/thextech-smbx`, and user directory for game saves, custom worlds, logs, screenshots will appear at `~/.thextech-smbx` directory.

```bash
yay -Sua --batchinstall thextech-supermariobrosx
```


## macOS
There are unsigned packages for macOS, you are required to unlock them at the Gatekeeper manually.
* [SMBX for both Intel and Apple Silicon (M1)](https://builds.wohlsoft.ru/macosx/thextech-super-mario-bros-x-macos-uni-main.dmg)

**Note:** On Apple Silicon (M1) devices, you will need to run the `xattr -rd com.apple.quarantine "Super Mario Bros. X.app"` from your terminal at the applications directory to get the game work.


## WebAssembly - Emscripten
This is the special version of the game that can work in your browser! Install it on your webserver to enjoy the game. If you want to add custom episodes or customize assets, you should build the game from sources (the manual on how to make that is here: [[Building-on-Emscripten]]).
* [Self-hosted WebAssembly package for SMBX](https://builds.wohlsoft.ru/webassembly/thextech-super-mario-bros-x-webassembly-main.tar.gz)

## Assets archive
This is the archive that contains the game resources for "Super Mario Bros. X" which you can download with the purpose to play the game on Android, prepare the debug environment for your hacking, produce macOS or Emscripten builds that includes the game resources, or upgrade existing game without touching of the engine.
* [Download the "Super Mario Bros. X" assets archive](https://wohlsoft.ru/TheXTech/_downloads/thextech-smbx13-assets-full.7z)

## Android
To get this game to work on Android, you should [download the plain runtime engine](#android) above and the game assets archive you should unpack on your device in order to get the game to work.
