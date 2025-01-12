The game should work with a default GCC compiler, included with Haiku Beta 1 and higher.

This build is very similar to Linux/xBSD build, however, it has some differences that you need to pay attention on some cases: A build-in-place of SDL2 gives a not working properly build, therefore, you need to use an SDL2 from the system (it can be installed via `pkgman` from the terminal).

## Dependencies
Open the terminal and install the necessary dependencies if they are missing:
```bash
pkgman install libsdl2 libsdl2_devel cmake ninja git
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
   mkdir build
   cd build
   ```

2. **Run a CMake configuring:**
   ```bash
   # when you want to use the regular GNU Make
   cmake -DCMAKE_BUILD_TYPE=Debug ..
   ```
   ```bash
   # OR when you want to use Ninja which does better parallel processes management
   cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug ..
   ```
   **A note:** if you going to deploy a release build, the "MinSizeRel" configuration is suggested.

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
The built game will not work until you will prepare the game root. Please prepare the game root until you will be able to run a game. The game root by default is located in your home directory and you can have multiple builds with different configurations and modes, all will use the same game root directory at your home directory.

1. Make a folder in your home directory:
   ```bash
   mkdir -p "~/config/settings/TheXTech/"
   ```
(**Note:** When using build version older than 1.3.7, the `~/PGE_Project/thextech` path should be used instead.)

2. Download an archive with compatible assets:
   * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-smbx13-assets-full.7z)
   * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-adventure-of-demo-assets-full.7z)
   * Or any other TheXTech-compatible game pack that you may find [here](Game-assets-packages) or downloaded from somewhere also.
3. Unpack the content of the archive into your `~/config/settings/TheXTech/assets/<pack>` directory (Where `<pack>` is a game pack directory name, choose any that should mean the game assets pack that you chosen to unpack here),
4. Run the game. This will prepare `worlds` and `battle` subdirectories for your asset pack.
5. Find the `~/config/settings/TheXTech/worlds/<pack-id>/` directory. (`<pack-id>` is determined by `gameinfo.ini` and might be different from `<pack>`.) Place any compatible episodes you have into this worlds directory (all episodes made for an original SMBX 1.3 and earlier will work here). Optionally you can place any level files which will be used for battle arena purposes into the `~/config/settings/TheXTech/battle/<pack-id>/` directory.
6. Once your game root directory is ready, feel free to run the `output/bin/thextech` binary to start a game.
