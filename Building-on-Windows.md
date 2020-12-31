The game should work with MinGW-w64 (both 32 and 64 bit), Clang, or with MSVC at least 2017 on your choice. A compiler must support the C++11 standard. With the MSVC 2019 and CMake, you also can produce the ARM64 build.

**If you going to use Qt Creator for a development process, [please read this manual](https://wohlsoft.ru/pgewiki/Installing_Qt_on_Windows) to properly install Qt toolchain on Windows.**

After you will install compiler toolchains, [CMake](https://cmake.org/download/), [Git](https://git-scm.com/download/win), [Mercurial](https://www.mercurial-scm.org/downloads), and (optionally) a [Ninja-Build](https://github.com/ninja-build/ninja/releases) (You need to put an EXE file into any folder available in PATH environment, for example, the same place where your compiler executables are placed), you can run the build!

- **Clone repository:**
```cmd
git clone https://github.com/Wohlstand/TheXTech.git
```

- **Make sure all submodules where pulled, otherwise, it won't build:**
```cmd
cd TheXTech
git submodule init
git submodule update
```
Keep a note that these commands usually printing nothing.

## Building with MinGW from the command line
- **Make the building directory:**
```cmd
md build
cd build
```
**CAUTION:** Please make a shorter build path (for example `C:\Repos\xtech-32` or `C:\Repos\xtech-64`, or `E:\my\xt-32`) to avoid the "path too long" error while unpacking sources of SDL2 dependency.

- **Run a CMake configuring from a command line:**
If you going to use the MinGW toolchain, be sure the "bin" folder of the necessary toolchain is available in the PATH environment!
```cmd
# when you want to use the regular GNU Make
cmake -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Debug ..
```
```cmd
# OR when you want to use Ninja which does better parallel processes management
cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug ..
```
**A note:** if you going to deploy a release build, the "MinSizeRel" configuration suggested.

- **Run the build itself:**
```cmd
# Run regular GNU Make build with 4 parallel tasks (suggested on 4-core CPU, if you have more cores, use a different number than 4)
mingw32-make -j 4
```
```cmd
# Or run a Ninja build
ninja
```

After the build will be complete, you can run the game at `output\bin\thextech.exe`. Before that, you need to prepare a game root directory at your user directory.


## Building with MinGW from Qt Creator
If you have to use Qt Creator IDE, you can simply open the CMakeLists.txt as a project, it will be automatically configured with toolchains you will choose for that. Make only sure that build directories where short, otherwise build will fail with a "too long path" error in a process of unpacking a source code of SDL2 dependency.


## Building in Visual Studio 2017/2019
Visual Studio since 2017 supports a direct building of CMake projects, you can open the directory of TheXTech's episode root as a project!

Once you will open it, make a small tune of `CMakeSettings.json`: change `buildRoot` and `installRoot` with some shorter paths (for example `C:\Repos\xtech-32` or `C:\Repos\xtech-64`, or `E:\my\xt-32`) to avoid the "path too long" error while unpacking sources of SDL2 dependency.

Then, start a build.

After the build will be complete, you can run the game. Before that, you need to prepare a game root directory at your user directory.

~~**CAUTION**: If you want to use CMake to generate the Visual Studio project, keep a note that MSBuild doesn't properly handle external projects, therefore a build will fail on an attempt to use headers of SDL2. Probably this can be escaped with a manual building or downloading a ready for use builds, and manual installing of them into your Visual C++ libraries directory. Ninja build system suggested.~~ Seems works fine on MSVC 2019.

## Building for ARM64 with the Virual Studio 2019 and CMake
To produce the assembly for ARM64 architecture, you need to run the next from your MSVC 2019 command line:
```cmd
md build
cd build
cmake -G "Visual Studio 16 2019" -A ARM64 -DCMAKE_BUILD_TYPE=Debug ..
```
And then, run a build itself:
```
cmake --build . --config Debug --parallel 3
```


## Running and debugging a build
The built game will not work until you will prepare the game root. Please prepare the game root until you will be able to run a game. The game root by default is located at your home directory and you can have multiple builds with different configurations and modes, all will use the same game root directory at your home directory.

- Make a folder in your home directory:
```cmd
md %UserProfile%\.PGE_Project
md %UserProfile%\.PGE_Project\thextech
```
**Note:** Where `%UserProfile%` is an environment variable that contains a path to your user directory, for example, `C:\Users\Wohlstand`.
**Tip:** Instead of manual directory making, try to run the game executable: it will span an error of missing UI assets, and will automatically create the tree of directories!

- Download one of two archives with compatible assets:
  * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/thextech-smbx13-assets-full.7z)
  * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/thextech-adventure-of-demo-assets-full.7z)
- Unpack the content of an archive into your `%UserProfile%\.PGE_Project` directory
- Make in the `%UserProfile%\.PGE_Project` directory the "worlds" folder and put any compatible episodes you have (all episodes made for an original SMBX 1.3 and earlier will work here). Optionally you can make the "battle" folder and put a bunch of level fils which will be used for battle arena purposes.
- Once your game root directory is ready, feel free to run the `output\bin\thextech.exe` binary to start a game.