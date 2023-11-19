In November 2023, experimental support for Nintendo Wii U was added to TheXTech.

# Dependencies
Building the Nintendo Wii U version of the game requires the homebrew toolchain [devkitPro](https://devkitpro.org/wiki/Getting_Started). devkitPro is supported on Linux, macOS and Windows. Wii U builds have primarily been tested on Linux-based operating systems. Please follow your platform's appropriate steps to install the devkitPro, and ensure that the environment variables `DEVKITPRO` and `DEVKITPPC` is set as per the official instructions.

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

# Building

1. **Clone repository:**
   ```bash
   # Clone TheXTech repo
   git clone https://github.com/Wohlstand/TheXTech.git
   ```

2. **Make sure all submodules have been pulled, otherwise, it won't build:**
   ```bash
   cd TheXTech
   git submodule init
   git submodule update
   ```

3. **Make the building directory:**
   ```bash
   mkdir build-wiiu
   cd build-wiiu
   ```

4. **Run CMake configuration:**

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

5. **Run the build itself:**
   ```bash
   # Run regular GNU Make build with 4 parallel tasks (suggested on 4-core CPU, if you have more cores, use a different number than 4)
   make -j 4
   ```
   ```bash
   # Or run a Ninja build
   ninja
   ```

## Running and debugging a build
The built game will not work until you will prepare the game root. The game root by default for Nintendo Wii U is located at `sd:/wiiu/thextech/`. Please create this directory and place your preferred game assets inside that directory before attempting to launch the Nintendo Wii U version of the game. For debugging purposes you may simply copy a standard TheXTech asset pack to this directory, but see below for advice to significantly speed up the game.

### Running game on hardware
Once the game is built and assets directory is ready, you can install the executable itself:
- Create the directory `sd:/apps/wiiu/thextech/`
- Find in the build directory files `icon.png`, `meta.xml`, and `thextech.rpx`. Copy them into new-made `sd:/wiiu/apps/thextech-wiiu/` directory.
- Once you done that, you can open the Homebrew Launcher, and find the TheXTech game in the list.

### Creating a WUHB pacckage
To get an ability to run multiple different games, and also, improve the file system performance, you can make a WUHB package using an assets package and the game executable. The `wuhbtool` from the set of DevkitPro toolset should help you in this process.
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
- Unpack an assets pacakge into any convenient directory, but, keep it clean and don't put any other files into it: only content of archive.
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

When running game as WUHB package, all logs, screenhots, etc. will be saved on your SD card or USB stick at the `sd:/wiiu/thextech-user/<title-id>/` directory. Where `<title-id>` is a hexidecimal identifier of the genreated WUHB file, and it will gets changed when you rename the WUHB file into any other name. At the `sd:/wiiu/thextech-user/<title-id>/worlds/` you can put any custom episodes you want without the necessary to repack the WUHB file.


### Running game on CEMU emulator
You also can run the game on the CEMU emulator (You need latest development version!): you can simply open the `thextech.rpx` through the emulator directly. Highly recommended to run the emulator with the `--force-interpreter` command-line argument because of bugs in the CEMU's recompiler are didn't resolved yet.

## Troubleshooting
* Please ensure you have the latest devkitPro installed
* Please ensure that the `DEVKITPRO` and `DEVKITPPC` environment variables are set OR exported in your `.bashrc` (or similar)
* Please ensure that your assets are installed at `sd:/wiiu/thextech/`
