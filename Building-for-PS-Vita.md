In August of 2021, support for PS Vita builds was added to TheXTech. The best part is that all related CMake files were updated to allow easy and convenient setup of Makefiles.

## Dependencies
Building the PS Vita version of the game requires the homebrew [VitaSDK](https://vitasdk.org/). VitaSDK is supported on Linux, macOS, and Windows. Vita builds have primarily been tested on Linux-based operating systems and macOS Catalina and Big Sur. Please follow your platform's appropriate steps to install the VitaSDK, and ensure that the environment variable `VITASDK` is set as per the official instructions.

Once VitaSDK is installed, you'll be using the CMake parameter `-DCMAKE_TOOLCHAIN_FILE` to tell CMake what parameters, compilers, and arguments it should use to cross-compile for PS Vita.

For example:
```bash
# Simplest PS Vita cross-compilation example
cmake -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake
```

The only externally required dependency for the PS Vita build is CGLM. It can very easily be tweaked to make & install for the PS Vita with the following steps:
```bash
# Cross-compiling cglm for PS Vita

git clone https://github.com/recp/cglm.git
cd cglm
sed -i "s|-Werror||g" CMakeLists.txt
cmake -B build-vita \
    -DCMAKE_INSTALL_PREFIX=$VITASDK/arm-vita-eabi \
    -DCGLM_STATIC=ON -DCGLM_SHARED=OFF -DCMAKE_BUILD_TYPE=MinSizeRel \
    -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake .
cmake --build build-vita --target all
cmake --build build-vita --target install
```

It is also recommended that you clone, build, and install the latest [vitaGL](https://github.com/Rinnegatamante/vitaGL) from Rinnegatamante's GitHub repository.

```bash
# Cross-compiling the latest vitaGL for PS Vita

git clone https://github.com/Rinnegatamante/vitaGL.git
cd vitaGL
NO_DEBUG=1 NO_TEX_COMBINER=1 make
make install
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
If you want to build the latest in-development version, then, instead of downloading the archive, you can clone the repository itself by running this in a terminal (please open the terminal at the directory where you want to put the clonned repository, so, you will know where it is):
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
   mkdir build_vita
   cd build_vita
   ```

2. **Run CMake configuration:**

   **For the optimized, fast build**
   ```bash
   # when you want to use the regular GNU Make
   cmake -DCMAKE_BUILD_TYPE=MinSizeRel \
         -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake ..
   ```
   ```bash
   # OR when you want to use Ninja which does better parallel processes management
   cmake -G Ninja -DCMAKE_BUILD_TYPE=MinSizeRel \
                  -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake ..
   ```

   **For a slower, debug build (useful for symbols)**
   ```bash
   # when you want to use the regular GNU Make
   cmake -DCMAKE_BUILD_TYPE=Debug \
         -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake \
      ..
   ```
   ```bash
   # OR when you want to use Ninja which does better parallel processes management
   cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug \
                  -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake ..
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

## Running and debugging a build
The built game will not work until you will prepare the game root. You must prepare the game root before you will be able to run a game. The game root by default for PS Vita is located at `ux0:data/TheXTech/`. Please create this directory and place your preferred game assets inside that directory before attempting to launch the PS Vita version of the game.

1. Download archives with compatible assets:
   * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-smbx13-assets-full.7z)
   * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-adventure-of-demo-assets-full.7z)
2. Move the built `thextech.vpk` file to your PS Vita and install it with VitaShell.
3. Launch the game once to prepare the system directories. It should ask you to install asset packs. After you have launched the game, `ux0:data/TheXTech/assets/` should exist.
4. Unpack the content of your downloaded archive into a `ux0:data/TheXTech/assets/<pack>` directory, where `<pack>` is any name of your choosing. (The engine does not care about this name.)
5. (Optional) Launch the game again to initialize your asset pack's `worlds` and `battle` folders. This makes it easier to place your own episodes and battle levels.
6. Find the `ux0:data/TheXTech/worlds/<pack-id>/` directory for each asset pack you have installed. (`<pack-id>` is determined by `gameinfo.ini` and may be different from `<pack>`. It is `smbx` for the SMBX 1.3 assets pack and `aod` for the Adventures of Demo assets pack.) Put any compatible episodes you have in the `worlds/<pack-id>/` folder (all episodes made for an original SMBX 1.3 and earlier will work here). Optionally you can put a bunch of level files which will be used for battle arena purposes into the `ux0:data/TheXTech/battle/<pack-id>/` directory.
7. TheXTech for PS Vita should now be in your PS Vita's livearea! Run the game and have a blast!


**Troubleshooting:**
* Please ensure you have the latest vitasdk installed
* Please ensure that the `VITASDK` environment variable is set OR exported in your `.bashrc` (or similar)
* Please ensure that the latest vitaGL and cglm libraries are built and installed in your VITASDK directory
