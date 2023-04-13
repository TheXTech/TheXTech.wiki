To build the game for Android, you will need to install the [Android Studio](https://developer.android.com/studio) from the official site.

Once you will install the Android Studio, you will need to install the next components:
* Android SDK 30+
* Android NDK
* CMake
* Ninja

## Preparing to build
1. First off, clone the repository:
```bash
git clone https://github.com/Wohlstand/TheXTech.git
```

2. Make sure all submodules were pulled, otherwise, it won't build:
```bash
cd TheXTech
git submodule init
git submodule update
```

3. And now, open the project in Android Studio: the project you need to open and build is located in the `android-project` sub-directory of the repository.

## Building code
From the Android Studio, you can run the `Build -> Make` to compile the project or `Build -> Generate signed Bundle /  APK` to get the ready-for-use APK file you may share with other people and install on any devices directly.

## Deployment of built stuff
The APK you have built can be simply installed into the device through ADB or by the manual placement into the device and installing via any file manager.

To make it work right you will need:
* Download any of [game assets packages](Game-assets-packages) and unpack it into the convenient directory.
* Run the game and select the directory that contains assets you had to unpack.