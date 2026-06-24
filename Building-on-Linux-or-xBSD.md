The game should work with GCC, Clang, or IntelCC on your choice. A compiler must support the C++11 standard.

After you will install compiler toolchains, CMake, GIT, and (optionally) a ninja-build, you can run the build!

## Dependencies
Until you will get the ability to build the game, there are next dependencies you will need to install:

### Ubuntu / Debian / Mint
```
sudo apt-get install gcc g++ git cmake ninja-build libsdl2-dev libpng-dev libjpeg-dev
```

### RedHat 8+ / CentOS 8+ / Fedora
```
sudo dnf install gcc gcc-c++ git cmake ninja-build SDL2-devel libpng-devel openjpeg-devel alsa-lib-devel libXext-devel
```

### CentOS 7
```
sudo yum install gcc gcc-c++ git cmake ninja-build SDL2-devel libpng-devel openjpeg-devel alsa-lib-devel
```

### FreeBSD
```
sudo pkg install git cmake ninja png jpeg hidapi libglvnd
```

# Build
These instructions should work regardless of your experience, but they don't include all the explanations of how systems like git submodules or the CMake configure/build process work. Please look these up if you have any confusion as you are building.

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
If your version of git doesn't support `--recurse-submodules`, you cloned without it, or a new submodule has been added to the repository since you cloned: manually initialize and update all submodules. **Otherwise, it won't build.**
```bash
git submodule update --init --recursive
```


## Building
At the TheXTech's source code directory, run next commands in the terminal:

1. **Make the building directory:**
   ```bash
   mkdir build
   cd build
   ```

2. **Run a CMake configuring:**

   **For the local debugging**
   ```bash
   # when you want to use the regular GNU Make
   cmake -DCMAKE_BUILD_TYPE=Debug ..
   ```
   ```bash
   # OR when you want to use Ninja which does better parallel processes management
   cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug ..
   ```

   **To produce the release build you plan to share with others (this example uses Ninja)**
   ```bash
   cmake -G Ninja \
       -DCMAKE_BUILD_TYPE=MinSizeRel \
       -DUSE_SYSTEM_SDL2=OFF \
       -DUSE_SYSTEM_LIBS=OFF \
       -DUSE_STATIC_LIBC=ON \
       -DPGE_SHARED_SDLMIXER=OFF \
   ..
   ```

   **A note for ppc64xx builds:** If build fails on your systems with PNG build errors, please add the `-DUSE_FREEIMAGE_SYSTEM_LIBS=ON` flag to use PNG and JPEG libraries from the system if the project gets unbuildable.

   **A note for Fedora distros:** You will need to install the `libXext-devel` package in order to build the project.

3. **Run the build itself:**

   If you generated regular GNU Makefiles in the last step:
   ```bash
   # Run regular GNU Make build with 4 parallel tasks
   # (suggested on 4-core CPU, if you have more cores, use a different number than 4)
   make -j 4
   ```

   If you generated `build.ninja` files (using `cmake -G Ninja ...`, such as in the release example) in the last step:
   ```bash
   ninja
   ```

   Now, you should be able to find your binaries in `output/bin`. See the next section for how to run them!


## Running and debugging a build
The built game will not work until you will prepare the game root. Please prepare the game root until you will be able to run a game. The game root by default is located in your home directory and you can have multiple builds with different configurations and modes, all will use the same game root directory at your home directory.

1. Make a folder in your home directory:
```bash
mkdir -p ~/.local/share/TheXTech/
```

(**Note:** in older versions of the game, `~/.PGE_Project/thextech` was used.)

2. Download one of two archives with compatible assets:
   * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-smbx13-assets-full.7z)
   * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-adventure-of-demo-assets-full.7z)
3. Unpack the content of the archive into a `~/.local/share/TheXTech/assets/<pack>/` directory (you can choose `<pack>` here)
4. Verify that `~/.local/share/TheXTech/assets/<pack>/gameinfo.ini` exists. The game will look for it.
5. Once your game root directory is ready, feel free to run the `output/bin/thextech` binary (or the "Run"/"Debug" button at your IDE) to start a game.
6. After first launch, there should exist a `~/.local/share/TheXTech/worlds/` directory with a subdirectory for every asset pack. (The subdirectory is determined by `gameinfo.ini` and may be different from your original `<pack>`.) You may put any compatible episodes you have in this directory. (All episodes made for an original SMBX 1.3 and earlier will work in `~/.local/share/TheXTech/worlds/smbx/`.) Optionally you can put any battle levels in the "battle" folder for your asset pack, for battle arena purposes.


## Packages creation
You can produce the game build that will be suitable for installable packages if you follow the next conditions:
* Suggested to use the system-wide installed SDL2 `-DUSE_SYSTEM_SDL2=ON`. Use the vendored SDL2 version once a system-wide version is too old (the minimal SDL2 version supported is 2.0.8)
* Disable the shared mode of MixerX using the `-DPGE_SHARED_SDLMIXER=OFF` flag.
* Make usage of system-wide libPNG and libJPEG: `-DUSE_FREEIMAGE_SYSTEM_LIBS=ON`.
* If you have significantly modified TheXTech's code, change the directory prefix using `-DTHEXTECH_DIRECTORY_PREFIX="prefix"` (the default prefix is `TheXTech`), and customize the executable name using `-DTHEXTECH_EXECUTABLE_NAME="gamename"` to avoid the possible name collision.
* The game will look for system-wide asset packages in `/usr/share/games/<prefix>/<pack-id>/` (by default `/usr/share/games/TheXTech/<pack-id>/`). You can install assets to this location using a no-arch companion package.
* The game will place user data in `~/.local/share/<prefix>/` (actually, `$XDG_DATA_HOME/<prefix>/`). This includes settings, game saves, taken screenshots and GIF recordings, logs, and user-provided episodes and battle levels.
* The following CMake flags were used in versions of TheXTech older than v1.3.7 and are no longer used: `THEXTECH_FIXED_ASSETS_PATH`, `THEXTECH_USER_DIR_NAME`.

**Troubleshooting:**
* On ArchLinux, please avoid using the `-Wformat` and `-Wformat-security` arguments as they break the libFfeeImage build.

### DEB example
Here is a little script example on how to make the DEB package on Ubuntu 20.04 for amd64 architecture:

```bash
# Create a build directory
mkdir build-deb
cd build-deb

# Configure the build
cmake \
    -G Ninja \
    -DPGE_SHARED_SDLMIXER=OFF \
    -DUSE_SYSTEM_SDL2=ON \
    -DUSE_FREEIMAGE_SYSTEM_LIBS=ON \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_BUILD_TYPE=MinSizeRel \
    -DTHEXTECH_PACKAGE_NAME="thextech-bin" \
    -DTHEXTECH_INSTALLER_PACKAGE_NAME="thextech-bin" \
    \
    -DCPACK_GENERATOR=DEB \
    -DCPACK_DEBIAN_PACKAGE_HOMEPAGE="https://wohlsoft.ru" \
    -DCPACK_DEBIAN_PACKAGE_RELEASE=1 \
    -DCPACK_DEBIAN_PACKAGE_ARCHITECTURE=amd64 \
    -DCPACK_DEBIAN_PACKAGE_DEPENDS="libsdl2-2.0-0, libpng16-16, libjpeg8" \
    -DCPACK_DEBIAN_PACKAGE_DESCRIPTION="TheXTech - the modern C++ port and successor of the SMBX engine" \
..

# Build the project
ninja

# Pack the project
cpack .
```

Extra parameters for DEB that you can set: https://cmake.org/cmake/help/v3.14/cpack_gen/deb.html

Please edit this script to fit the thing into your local system specifics.

### RPM example

Here is a little script example on how to make the RPM package for x86_64 architecture:

```bash
# Create a build directory
mkdir build-deb
cd build-deb

# Configure the build
cmake \
    -G Ninja \
    -DPGE_SHARED_SDLMIXER=OFF \
    -DUSE_SYSTEM_SDL2=ON \
    -DUSE_FREEIMAGE_SYSTEM_LIBS=ON \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_BUILD_TYPE=MinSizeRel \
    -DTHEXTECH_PACKAGE_NAME="thextech-bin" \
    -DTHEXTECH_INSTALLER_PACKAGE_NAME="thextech-bin" \
    \
    -DCPACK_GENERATOR=RPM \
    -DCPACK_RPM_PACKAGE_URL="https://wohlsoft.ru" \
    -DCPACK_RPM_PACKAGE_RELEASE=1 \
    -DCPACK_RPM_PACKAGE_ARCHITECTURE=x86_64 \
    -DCPACK_RPM_PACKAGE_REQUIRES="SDL2, libpng" \
    -DCPACK_RPM_PACKAGE_DESCRIPTION="TheXTech - the modern C++ port and successor of the SMBX engine" \
..

# Build the project
ninja

# Pack the project
cpack .
```

Extra parameters for RPM that you can set: https://cmake.org/cmake/help/v3.14/cpack_gen/rpm.html

Please edit this script to fit the thing into your local system specifics.
