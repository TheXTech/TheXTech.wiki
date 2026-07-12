**THIS IS A HEAVILY DRAFT ARTICLE, STILL WORK IN PROCESS, MANY GARBAGE FROM macOS BUILD ARTICLE IS HERE. This only valid for `wip-ios-support` branch yet.**

To build the game for iOS you are required to have macOS platform. And depending on the version of Xcode and the iOS SDK, you can build for modern iOS (down to iOS 12) as well as for legacy iOS (down to iOS 9).

First, you need to install the [Xcode](https://developer.apple.com/xcode/) and CMake (install it [manually](https://cmake.org/download/), or use the [HomeBrew](https://brew.sh/) or [MacPorts](https://www.macports.org/) to install it from a command line) to build a project.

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

   **Debug builds:**
   ```bash
   # To configure build for a Debug for the modern iOS using latest Xcode and iOS SDK
   cmake -G Xcode -DCMAKE_SYSTEM_NAME=iOS -DCMAKE_OSX_DEPLOYMENT_TARGET=12.0 ..
   ```
   ```bash
   # To configure build for a Debug for the legacy 32-bit iOS (You need to run the build on macOS 10.15 Catalina and have the Xcode 12 installed)
   cmake -G Xcode -DCMAKE_SYSTEM_NAME=iOS -DCMAKE_OSX_DEPLOYMENT_TARGET=9.0 ..
   ```

   And then, open the generated `TheXTech.xcodeproj` in the Xcode. Click at the project's root at the left-top side of the list, then select the "thextech" component, open the "Code signing" tab, and assign your signature to the runtime (if you build for a real hardware). Then, try to build the project itself. If you want to run it on real hardware, please connect your iOS device (iPhone / iPad), and make sure to mark your computer being trusted.

3. **Build an IPA for a release**
   To build a release, we need to produce an unsigned builds, that's can be done just from the terminal without Xcode opening. This build gets being signed by users during side-load installation or installation to Jailbroken devices:
   ```bash
   # To configure build for an unsigned Release for the modern iOS using latest Xcode and iOS SDK
   cmake -G Xcode -DCMAKE_SYSTEM_NAME=iOS -DCMAKE_OSX_DEPLOYMENT_TARGET=9.0 -DCMAKE_OSX_ARCHITECTURES="arm64" -DCMAKE_XCODE_ATTRIBUTE_CODE_SIGNING_ALLOWED="NO" -DCMAKE_XCODE_ATTRIBUTE_CODE_SIGNING_REQUIRED="NO" ..
   ```
   ```bash
   # To configure build for an unsigned Release for the legacy 32-bit iOS (You need to run the build on macOS 10.15 Catalina and have the Xcode 12 installed)
   cmake -G Xcode -DCMAKE_SYSTEM_NAME=iOS -DCMAKE_OSX_DEPLOYMENT_TARGET=9.0 -DCMAKE_OSX_ARCHITECTURES="armv7" -DCMAKE_XCODE_ATTRIBUTE_CODE_SIGNING_ALLOWED="NO" -DCMAKE_XCODE_ATTRIBUTE_CODE_SIGNING_REQUIRED="NO" ..
   ```

   **Then, run the build itself:**
   ```bash
   # Run Xcode build with 4 parallel tasks (suggested on 4-core CPU, if you have more cores, use a different number than 4)
   cmake --build . --config MinSizeRel -j 4
   ```

   **After build is done, run this to pack the IPA:**
   ```bash
   cpack -C MinSizeRel  --verbose .
   ```

   After everything, you will get the `thextech-x.x.x.x.ipa` file at the build root directory. Then you can try to sign and install it to your device.

## Building with Xcode
With the use of CMake, you can use the "Xcode" generator to get the working project for Xcode IDE. Open it and try to build a game with it!

After the build will be complete, you can run the game. Before that, you need to prepare a game root directory in your user directory.


## Running and debugging a build
The built game will not work until you will prepare the game root. Please prepare the game root until you will be able to run a game. The game root by default is located in your home directory and you can have multiple builds with different configurations and modes, all will use the same game root directory at your home directory.


1. Run `TheXTech.app` to initialize TheXTech's user data. It will complain that it cannot find any game assets.
2. A folder should be present at `~/TheXTech Games/TheXTech/assets/`.
3. Download and extract one of two archives with compatible assets:
   * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-smbx13-assets-full.7z)
   * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-adventure-of-demo-assets-full.7z)
4. Copy your game assets directory to `~/TheXTech Games/TheXTech/assets/<pack>` (you can choose `<pack>`).
5. Verify that `~/TheXTech Games/TheXTech/assets/<pack>/gameinfo.ini` exists. The game will look for it.
6. Run the game! If you have multiple asset packs installed, you will be prompted to pick one on game start.
7. Find the "worlds" directory for your asset pack at `~/TheXTech Games/TheXTech/worlds/<pack-id>/`. (`<pack-id>` might be different from the name of your assets folder. It is determined by `gameinfo.ini`.) Put any compatible episodes you have here (all episodes made for an original SMBX 1.3 and earlier will work here, also episodes designed for TheXTech exclusively).
7. Optionally, install your own battle levels into `~/TheXTech Games/TheXTech/battle/<pack-id>/`. These will be used for battle arena purposes.
