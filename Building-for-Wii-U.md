In November 2023, experimental support for Nintendo Wii U was added to TheXTech.

# Dependencies
Building the Nintendo Wii U version of the game requires the homebrew toolchain [devkitPro](https://devkitpro.org/wiki/Getting_Started). devkitPro is supported on Linux, macOS and Windows. Wii U builds have primarily been tested on Linux-based operating systems. On Windows, right now the **build will fail in any way** because of the [build-system side bugs exclusively on the Windows](https://devkitpro.org/viewtopic.php?t=9675) (a conflicting between MSyS, GNU Make, Ninja, and Windows itself that results an invalid build scripts). So, you may want to run a VM with any Linux distro installed, or use the WSL environment (however, it has other problems that might occur on your end, pay attention on this). Please follow your platform's appropriate steps to install the devkitPro, and ensure that the environment variables `DEVKITPRO` and `DEVKITPPC` is set as per the official instructions.

Once devkitPro is installed, you'll be using the CMake parameter `-DCMAKE_TOOLCHAIN_FILE` to tell CMake what parameters, compilers, and arguments it should use to cross-compile for Nintendo Wii U.

For example:
```bash
# Simplest Nintendo Wii cross-compilation example
cmake -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/WiiU.cmake
```

You are required to install the **wiiu-sdl2** package using the `dkp-pacman` utility, for example on Linux and or on macOS:

```bash
sudo dkp-pacman -S wiiu-sdl2
```

## Preparing to build
Before to start the build, you should obtain the source code for TheXTech. You can use the stable version as well as the latest in-development to test out any new experimental features and receive any further bugfixes earlier.

### Stable version
If you want to build the stable version, you can simply download the source code archive from the official site or from GitHub releases:
- Download the source code archive from the [TheXTech's official page](https://wohlsoft.ru/projects/TheXTech/#links-src).
- Or download the source code archive from one of [GitHub releases pages](https://github.com/TheXTech/TheXTech/releases).

And then, unpack the archive and open the terminal at the just-now unpacked directory that contains the source code for TheXTech.

**Important note:** Please **never** use the "Source code" links at Github releases: **they are broken**. Instead, download the **thextech-full-src-v`*.*.*`.tar.gz** or **thextech-full-src-v`*.*.*`.tar.bz2** or **thextech-full-src-v`*.*.*`.zip** archive.

This project uses submodules and GitHub is unable to create source code packages that includes submodules too.

### Development version
If you want to build the latest in-development version, then, instead of downloading the archive, you can clone the repository itself by running this in a terminal (please open the terminal at the directory where you want to put the cloned repository, so, you will know where it is):
```bash
git clone --recurse-submodules https://github.com/TheXTech/TheXTech.git
```
If your version of `git` doesn't support `--recurse-submodules`, make sure all submodules have been pulled. Otherwise, **it won't build**:
```bash
cd TheXTech
git submodule update --init --recursive
```

## Building
At the TheXTech's source code directory, run next commands in the terminal:

1. **Make the building directory:**
   ```bash
   mkdir build-wiiu
   cd build-wiiu
   ```

2. **Run CMake configuration:**

   **For the optimized, fast build**
   ```bash
   # when you want to use the regular GNU Make
   cmake -DCMAKE_BUILD_TYPE=MinSizeRel \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/WiiU.cmake \
            -DCMAKE_INSTALL_PREFIX=$DEVKITPRO/portlibs/wiiu ..
   ```
   ```bash
   # OR when you want to use Ninja which does better parallel processes management
   cmake -G Ninja -DCMAKE_BUILD_TYPE=MinSizeRel \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/WiiU.cmake \
            -DCMAKE_INSTALL_PREFIX=$DEVKITPRO/portlibs/wiiu ..
   ```

   **For a slower, debug build (useful for verbose logging)**
   ```bash
   # when you want to use the regular GNU Make
   cmake -DCMAKE_BUILD_TYPE=Debug \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/WiiU.cmake \
            -DCMAKE_INSTALL_PREFIX=$DEVKITPRO/portlibs/wiiu ..
   ```
   ```bash
   # OR when you want to use Ninja which does better parallel processes management
   cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/WiiU.cmake \
            -DCMAKE_INSTALL_PREFIX=$DEVKITPRO/portlibs/wiiu ..
   ```

3. **Run the build itself:**
   ```bash
   # Run regular GNU Make build with 4 parallel tasks
   # (suggested on 4-core CPU, if you have more cores, use a different number than 4)
   make -j 4
   ```
   ```bash
   # Or run a Ninja build
   ninja
   ```

### Running game on hardware
Once the game is built, you can install the executable itself:
- Create the directory `sd:/wiiu/apps/TheXTech/` (or a folder under `apps/wiiu/ of your choosing)
- Find in the build directory files `icon.png`, `meta.xml`, and `thextech.rpx`. Copy them into new-made `sd:/wiiu/apps/TheXTech/` directory.
- Once you done that, you can open the Homebrew Launcher, and find the TheXTech game in the list.

### Running game on CEMU emulator
You also can run the game on the CEMU emulator (You need latest development version!): you can simply open the `thextech.rpx` through the emulator directly. Highly recommended to run the emulator with the `--force-interpreter` command-line argument because of bugs in the CEMU's recompiler are didn't resolved yet.

## Running and debugging a build
The built game will not work until you prepare the game root. You must prepare the game root before you will be able to run a game. The game root by default for Wii U is located at `sd:/wiiu/TheXTech/`. Please create this directory and place your preferred game assets inside that directory before attempting to launch the Wii U version of the game.

1. Download archives with compatible assets:
   * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-smbx13-assets-full.7z)
   * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-adventure-of-demo-assets-full.7z)
2. Launch the game once to prepare the system directories. It should ask you to install asset packs. After you have launched the game, `sd:/wiiu/TheXTech/assets/` should exist.
4. Unpack the content of your downloaded archive into a `sd:/wiiu/TheXTech/assets/<pack>` directory, where `<pack>` is any name of your choosing. (The engine does not care about this name.) Ensure that `sd:/wiiu/TheXTech/assets/<pack>/gameinfo.ini` exists. The game will look for it.
5. (Optional) Launch the game again to initialize your asset pack's `worlds` and `battle` folders. This makes it easier to place your own episodes and battle levels.
6. Find the `sd:/wiiu/TheXTech/worlds/<pack-id>/` directory for each asset pack you have installed. (`<pack-id>` is determined by `gameinfo.ini` and may be different from `<pack>`. It is `smbx` for the SMBX 1.3 assets pack and `aod` for the Adventures of Demo assets pack.) Put any compatible episodes you have in the `worlds/<pack-id>/` folder (all episodes made for an original SMBX 1.3 and earlier will work here). Optionally you can put a bunch of level files which will be used for battle arena purposes into the `sd:/wiiu/TheXTech/battle/<pack-id>/` directory.
7. TheXTech for Wii U should now be ready to run from your Homebrew Menu! Run the game and have a blast!

### Creating a WUHB package
To improve the file system performance, you can make a WUHB package using an assets package and the game executable. The `wuhbtool` from the set of DevkitPro toolset should help you in this process.
```
wuhbtool <rpx-file> <output> [options]

Global Options:
  -H --help
    Show help.
  --content=<content>
    Path to the /content directory
  --name=<name>
    Long name of the application
  --short-name=<short-name>
    Short name of the application
  --author=<author>
    Author of the application
  --icon=<icon>
    Application icon (128x128)
  --tv-image=<tv-image>
    Splash Screen image shown on the TV (1280x720)
  --drc-image=<drc-image>
    Splash Screen image shown on the DRC (854x480)
```
All that you need:
- Download an assets package that you want.
- Unpack an assets package into any convenient directory, but, keep it clean and don't put any other files into it: only content of archive. Make sure that `gameinfo.ini` exists. You may want to check the value of `pack-id` in `gameinfo.ini`.
- Open the terminal, and run the next command to generate the WUHB package:
```
wuhbtool \
    <path-to-thextech.rpx-file> \
    <path-to-the-game.wuhb-file> \
    --content="<path-to-assets-directory>" \
    --name="<Name-of-the-game>" \
    --short-name="<NoTG>" \
    --icon=<path-to-icon-file> \
    --author="Put-the-name-of-game-creator"
```
Example:
```
wuhbtool \
    /path/to/thextech.rpx \
    /path/to/SuperGame.wuhb \
    --content="/path/to/unpacked/SuperGameAssets" \
    --name="Super Game" \
    --short-name="SG" \
    --icon="/path/to/unpacked/SuperGameAssets/graphics/ui/icon/thextech_128.png" \
    --author="The Super Developer"
```
After running the command, you will get the WUHB file that you can use to put on your SD card and run it (or even install).

When running game as WUHB package, all logs, screenhots, etc. will be saved on your SD card or USB stick at the `sd:/wiiu/TheXTech/` directory. Some of these will be located in subdirectories based on `<pack-id>` (eg, `sd:/wiiu/TheXTech/screenshots/<pack-id>/`). At the `sd:/wiiu/TheXTech/worlds/<pack-id>/` directory, you can put any custom episodes you want without needing to repack the WUHB file.

## Troubleshooting
* Please ensure you have the latest devkitPro installed
* Please ensure that the `DEVKITPRO` and `DEVKITPPC` environment variables are set OR exported in your `.bashrc` (or similar)
* Please ensure that your assets are installed at `sd:/wiiu/TheXTech/`
