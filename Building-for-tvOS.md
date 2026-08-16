To build the game for tvOS you are required to have macOS platform. And depending on the version of Xcode and the tvOS SDK, you can build for modern tvOS (down to tvOS 12).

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

# Prepare the content directory
Unlike the iOS/iPadOS, you can't supply content with the normal way. You should build the project with referring the prepared content directory where you add all the necessary game packs and custom episodes that you want to include. There are two reasons for that:
- The tvOS doesn't offers the normal access to the storage. Some projects like RetroArch run their local web server to let users supply the content via the browser.
- Additionally, the tvOS doesn't give access to the persistent storage, instead it only allows the cache that might be cleaned-up in any time when tvOS will detect the memory is almost full. The only accessible persistent storage is the settings database that is used to store game settings and gamesaves in a compressed form up to 500 KB.

## And so, now, how to prepare the content directory itself:
1. Create somewhere an empty directory.
2. Create the `assets` sub-directory inside.
3. Download and extract one of two archives with compatible assets (or any other from the catalogue or anywhere also):
   * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-smbx13-assets-full.7z)
   * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/assets/thextech-adventure-of-demo-assets-full.7z)
4. Extract them into the `assets` sub-directory and make sure that content of each archive appears inside the own sub-directory and is not mixed in the same directory.
5. Optionally, create the `worlds` sub-directory if you want to put custom episodes. You need to also make a second sub-directory, for example `smbx` for the "Super Mario Bros. X" based episodes or `aod` for episodes made for the "Adventures of Demo" game. The stuff should be placed in the same manner as it gets placed when using a desktop variants.
6. Copy the path to the entire directory that contains `assets` and `worlds` sub-directories together. It will be used as a "content directory" below.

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
   # To configure build for a Debug for the modern tvOS using latest Xcode and tvOS SDK
   cmake -G Xcode \
     -DCMAKE_SYSTEM_NAME=tvOS \
     -DCMAKE_OSX_DEPLOYMENT_TARGET=12.0 \
     -DTHEXTECH_PRELOAD_ENVIRONMENT=/path/to/your/content/directory ..
   ```

   Where is the `/path/to/your/content/directory` - should be a path to the content directory. If you don't include it, you will be required to inject the content into the built IPA package manually.

   And then, open the generated `TheXTech.xcodeproj` in the Xcode. Click at the project's root at the left-top side of the list, then select the "thextech" component, open the "Code signing" tab, and assign your signature to the runtime (if you build for a real hardware). Then, try to build the project itself. If you want to run it on real hardware, please connect your Apple TV device, and make sure to mark your computer being trusted.

3. **Or, Run a CMake and build an IPA for a release**
   To build a release, we need to produce an unsigned builds, that's can be done just from the terminal without Xcode opening. This build gets being signed by users during side-load installation or installation to Jailbroken devices:
   ```bash
   # Build without pre-included content (to let users inject their content into IPA manually)
   cmake -G Xcode \
     -DCMAKE_SYSTEM_NAME=tvOS \
     -DCMAKE_OSX_DEPLOYMENT_TARGET=12.0 \
     -DCMAKE_OSX_ARCHITECTURES="arm64" \
     -DCMAKE_XCODE_ATTRIBUTE_CODE_SIGNING_ALLOWED="NO" \
     -DCMAKE_XCODE_ATTRIBUTE_CODE_SIGNING_REQUIRED="NO" ..
   ```

   ```bash
   # Build with pre-included content, you should put your VALID path to the content directory.
   cmake -G Xcode \
     -DCMAKE_SYSTEM_NAME=tvOS \
     -DCMAKE_OSX_DEPLOYMENT_TARGET=12.0 \
     -DCMAKE_OSX_ARCHITECTURES="arm64" \
     -DCMAKE_XCODE_ATTRIBUTE_CODE_SIGNING_ALLOWED="NO" \
     -DCMAKE_XCODE_ATTRIBUTE_CODE_SIGNING_REQUIRED="NO" \
     -DTHEXTECH_PRELOAD_ENVIRONMENT=/path/to/your/content/directory ..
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
Once the application was successfully built via Xcode, it gets installed to the device or to the simulator and it starts immediately. As the content is bundled with the application, you don't need any further actions. Just enjoy the game. The only last thing is needed - if you don't want play the game using the Siri Remote that has too few buttons, you can pair any gamepad using Bluetooth (Confirmed work with the Xbox Series gamepad).
