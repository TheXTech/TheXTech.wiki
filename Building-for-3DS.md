In December 2022, experimental support for Nintendo 3DS was added to TheXTech.

# Dependencies
Building the Nintendo 3DS version of the game requires the homebrew [devkitPro](https://devkitpro.org/wiki/Getting_Started). devkitPro is supported on Linux, macOS and Windows. Switch builds have primarily been tested on Linux-based operating systems. Please follow your platform's appropriate steps to install the devkitPro, and ensure that the environment variables `DEVKITPRO` and `DEVKITARM` is set as per the official instructions.

Once devkitPro is installed, you'll be using the CMake parameter `-DCMAKE_TOOLCHAIN_FILE` to tell CMake what parameters, compilers, and arguments it should use to cross-compile for Nintendo 3DS.

For example:
```bash
# Simplest Nintendo 3DS cross-compilation example
cmake -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/3DS.cmake
```

A patched version of the SDL2 is built as a part of the build process for TheXTech.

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
   mkdir build-3ds
   cd build-3ds
   ```

4. **Run CMake configuration:**

   **For the optimized, fast build**
   ```bash
   # when you want to use the regular GNU Make
   cmake -DCMAKE_BUILD_TYPE=MinSizeRel \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/3DS.cmake ..
   ```
   ```bash
   # OR when you want to use Ninja which does better parallel processes management
   cmake -G Ninja -DCMAKE_BUILD_TYPE=MinSizeRel \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/3DS.cmake ..
   ```

   **For a slower, debug build (useful for verbose logging)**
   ```bash
   # when you want to use the regular GNU Make
   cmake -DCMAKE_BUILD_TYPE=Debug \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/3DS.cmake ..
   ```
   ```bash
   # OR when you want to use Ninja which does better parallel processes management
   cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/3DS.cmake ..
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
The built game will not work until you will prepare the game root. The game root by default for Nintendo 3DS is located at `sdmc:/3DS/thextech/`. Please create this directory and place your preferred game assets inside that directory before attempting to launch the Nintendo 3DS version of the game. For debugging purposes you may simply copy a standard TheXTech asset pack to this directory, but see below for advice to significantly speed up the game.

### Asset conversion

The 3DS (especially the Old 3DS) has a slow CPU. This is generally not a problem for gameplay because TheXTech's internal engine is highly optimized, but can cause problems when decompressing PNG textures and playing SPC sound files during gameplay. A conversion script is provided at `utils/convertkit/gfx-convert-3ds.py`, which converts an asset pack archive or a folder containing episodes to 3DS-optimized formats. This conversion script is written in Python 3 and requires the ImageMagick `convert` and `ffmpeg` utilities to be present in your PATH.

### romfs packaging

`libctru` has a very slow filesystem library because all filesystem requests to the SD card need to be routed through the original 3DS firmware. This can be avoided by packaging all read-only assets into `romfs` archives, using the `mkromfs3ds` command included with devkitARM. The game's base assets should be installed at `sdmc:/3DS/thextech/assets.romfs`, and up to 52 other romfs packages containing episodes may also be copied to `sdmc:/3DS/thextech/`.

### Pre-converted asset packs

1. Download one of two archives with compatible assets:
   * [SMBX 1.3 assets](https://builds.wohlsoft.ru/3ds/assets-smbx13-3ds.zip)
   * [Adventures of Demo assets](https://builds.wohlsoft.ru/3ds/assets-aod-3ds.zip)
2. Rename the `romfs` archive to `sdmc:/3DS/thextech/assets.romfs`
3. Once your game root directory is ready, you can move the built `thextech.3ds` file to the `sdmc:/3ds/` directory (or any path of your preference) and run it through the Homebrew Launcher. You also can use the Citra emulator to verify the work of the game.

**Troubleshooting:**
* Please ensure you have the latest devkitPro installed
* Please ensure that the `DEVKITPRO` and `DEVKITARM` environment variables are set OR exported in your `.bashrc` (or similar)
* Please ensure that your assets are installed at `sdmc:/3ds/thextech/assets.romfs`
