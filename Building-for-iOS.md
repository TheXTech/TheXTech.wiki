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

## Prepare the code signing in the Xcode
When you want to install and debug the game to the hardware using the Xcode way to non-jailbroken devices, you are required to configure the code signing (using the basic free provisioning profile that is effective for 7 days), otherwise the build targeted to the device will fail. If you building the game for the simulator or for the sideloading using third-party tools, you can skip this step and build the unsigned package.

First off, you need to open Xcode's settings and the Accounts tab where you should add your Apple ID account. Once you done that, please make sure the "Development Team" is created. And once you done that, you need to open the executable's entry in the project, navigate the "Code signing" tab, and assign the "Automatic code-signing management", and select your Apple ID account, the "team" (or create it in a place), and make sure the application ID is valid. If not, change it into something custom. Once you done this correctly, the build should work.


## Building
At the TheXTech's source code directory, run next commands in the terminal:

1. **Make the building directory:**
   ```bash
   mkdir build
   cd build
   ```

2. **Run a CMake configuring for debugging via Xcode:**

   **Debug builds:**
   ```bash
   # To configure build for a Debug for the modern iOS using latest Xcode and iOS SDK
   cmake -G Xcode -DCMAKE_SYSTEM_NAME=iOS -DCMAKE_OSX_DEPLOYMENT_TARGET=15.0 ..
   ```
   ```bash
   # To configure build for a Debug for the modern iOS using Xcode and iOS SDK prior to 27 (Since Xcode 27, the iOS 15 is minimum)
   cmake -G Xcode -DCMAKE_SYSTEM_NAME=iOS -DCMAKE_OSX_DEPLOYMENT_TARGET=12.0 ..
   ```
   ```bash
   # To configure build for a Debug for the legacy 32-bit iOS (You need to run the build on macOS 10.15 Catalina and have the Xcode 12 installed)
   cmake -G Xcode -DCMAKE_SYSTEM_NAME=iOS -DCMAKE_OSX_DEPLOYMENT_TARGET=9.0 ..
   ```

   And then, open the generated `TheXTech.xcodeproj` in the Xcode. Click at the project's root at the left-top side of the list, then select the "thextech" component, open the "Code signing" tab, and assign your signature to the runtime (if you build for a real hardware). Then, try to build the project itself. If you want to run it on real hardware, please connect your iOS device (iPhone / iPad), and make sure to mark your computer being trusted.

3. **Or, Run a CMake and build an IPA for a release**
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
   cpack -C MinSizeRel .
   ```

   After everything, you will get the `thextech-x.x.x.x.ipa` file at the build root directory. Then you can try to sign and install it to your device.

## Running and debugging a build
Once you install the game, or ran it a first time (with a missing assets error showing), you will need to put the game data to TheXTech's directory.

1. Connect iPhone to a computer and then open "iPhone documents" at file manager of any operating system, or "Files" at the Finder on macOS.
2. A folder should be present at `TheXTech/assets/` at the Documents drive plugged to the computer. If you see the `TheXTech` directory (means the application is installed) but it contains nothing (no attempt to run the app), then create a directory and name it "assets".
3. Download and extract one of two archives with compatible assets:
   * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-smbx13-assets-full.7z)
   * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-adventure-of-demo-assets-full.7z)
4. Copy your game assets directory to `TheXTech/assets/<pack>` (you can choose `<pack>`).
5. Verify that `TheXTech/assets/<pack>/gameinfo.ini` exists. The game will look for it.
6. Run the TheXTech icon on the main screen! (or run it via the Xcode if you built a Debug verson). If you have multiple game packs installed, you will be prompted to pick one on game start.
7. Find the "worlds" directory for your asset pack at `TheXTech/worlds/<pack-id>/`. (`<pack-id>` might be different from the name of your assets folder. It is determined by `gameinfo.ini`.) Put any compatible episodes you have here (all episodes made for an original SMBX 1.3 and earlier will work here, also episodes designed for TheXTech exclusively).
7. Optionally, install your own battle levels into `TheXTech/battle/<pack-id>/`. These will be used for battle arena purposes.
