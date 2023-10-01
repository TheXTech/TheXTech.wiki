In September 2022, support for Nintendo Switch was added to TheXTech.

# Dependencies
Building the Nintendo Switch version of the game requires the homebrew [DevkitPro](https://devkitpro.org/wiki/Getting_Started). DevkitPro is supported on Linux, macOS and Windows. Switch builds have primarily been tested on Linux-based operating systems. Please follow your platform's appropriate steps to install the DevkitPro, and ensure that the environment variables `DEVKITPRO` and `DEVKITA64` is set as per the official instructions.

Once DevkitPro is installed, you'll be using the CMake parameter `-DCMAKE_TOOLCHAIN_FILE` to tell CMake what parameters, compilers, and arguments it should use to cross-compile for Nintendo Switch.

For example:
```bash
# Simplest Nintendo Switch cross-compilation example
cmake -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake -DCMAKE_INSTALL_PREFIX=$DEVKITPRO/portlibs/switch
```

You are required to install the [compatible SDL2](https://github.com/Wohlstand/SDL/tree/switch-sdl2-2.0.14-dev) version ~~(you should NOT install the SDL2 from the DevkitPro's repository because of its audio and touchscreen bugs)~~ (This problem got been fixed relatively recently: all submitted fixes are been released with recent updates).
```bash
# Cross-compiling SDL2 for Nintendo Switch
git clone https://github.com/Wohlstand/SDL.git -b switch-sdl2-2.0.14-dev --depth 1 SDL2
cd SDL2
cmake -B build-switch -G Ninja \
    -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake \
    -DCMAKE_PREFIX_PATH=$DEVKITPRO/portlibs/switch-local \
    -DCMAKE_PREFIX_PATH=$DEVKITPRO/portlibs/switch-local ..
cmake --build build-switch --target all -j4
sudo cmake --build build-switch --target install
```
**Note:** To avoid possible conflict with installed libraries, we will make our own "switch-local" directory to store our custom library builds.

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
   mkdir build-switch
   cd build-switch
   ```

4. **Run CMake configuration:**

   **For the optimized, fast build**
   ```bash
   # when you want to use the regular GNU Make
   cmake -DCMAKE_BUILD_TYPE=MinSizeRel \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake \
            -DCMAKE_PREFIX_PATH=/opt/devkitpro/portlibs/switch-local \
            -DCMAKE_INSTALL_PREFIX=$DEVKITPRO/portlibs/switch ..
   ```
   ```bash
   # OR when you want to use Ninja which does better parallel processes management
   cmake -G Ninja -DCMAKE_BUILD_TYPE=MinSizeRel \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake \
            -DCMAKE_PREFIX_PATH=/opt/devkitpro/portlibs/switch-local \
            -DCMAKE_INSTALL_PREFIX=$DEVKITPRO/portlibs/switch ..
   ```

   **For a slower, debug build (useful for symbols)**
   ```bash
   # when you want to use the regular GNU Make
   cmake -DCMAKE_BUILD_TYPE=Debug \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake \
            -DCMAKE_PREFIX_PATH=/opt/devkitpro/portlibs/switch-local \
            -DCMAKE_INSTALL_PREFIX=$DEVKITPRO/portlibs/switch ..
   ```
   ```bash
   # OR when you want to use Ninja which does better parallel processes management
   cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug \
            -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake \
            -DCMAKE_PREFIX_PATH=/opt/devkitpro/portlibs/switch-local \
            -DCMAKE_INSTALL_PREFIX=$DEVKITPRO/portlibs/switch ..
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
The built game will not work until you will prepare the game root. Please prepare the game root until you will be able to run a game. The game root by default for Nintendo Switch is located at `sdmc:/TheXTech/`. Please create this directory and place your preferred game assets inside that directory before attempting to launch the Nintendo Switch version of the game.

1. Download one of two archives with compatible assets:
   * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/thextech-smbx13-assets-full.7z)
   * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/thextech-adventure-of-demo-assets-full.7z)
2. Unpack the content of the archive into your `sdmc:/TheXTech/` directory
3. Make in the `sdmc:/TheXTech/` directory the "worlds" folder and put any compatible episodes you have (all episodes made for an original SMBX 1.3 and earlier will work here). Optionally you can make the "battle" folder and put a bunch of level files which will be used for battle arena purposes.
4. Once your game root directory is ready, you can move the built `thextech.nro` file to the `sdmc:/switch/` directory and run it through the homebrew launcher. You also can use the [Yuzu](https://yuzu-emu.org/) emulator to verify the work of the game.

**Troubleshooting:**
* Please ensure you have the latest DevkitPro installed
* Please ensure that the `DEVKITPRO` and `DEVKITA64` environment variables are set OR exported in your `.bashrc` (or similar)
* Please ensure that the latest SDL2 library is built and installed in your DEVKITPRO directory
