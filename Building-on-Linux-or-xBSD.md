The game should work with GCC, Clang or with IntelCC on your choice. A compiler must support the C++11 standard.

After you will install a compiler toolchains, CMake, GIT, Mercurial, and (optionally) a ninja-build, you can run the build!

- **Clone repository:**
```bash
git clone https://github.com/Wohlstand/TheXTech.git
```

- **Make sure all submodules where pulled, otherwise, it won't build:**
```bash
cd TheXTech
git submodule init
git submodule update
```

- **Make the building directory:**
```bash
mkdir build
cd build
```

- **Run a CMake configuring:**
```bash
# when you want to use the regular GNU Make
cmake -DCMAKE_BUILD_TYPE=Debug ..
```
```bash
# OR when you want to use Ninja which does better parallel processes management
cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug ..
```
**A note:** if you going to deploy a release build, the "MinSizeRel" configuration suggested.
**A note for ppc64xx builds:** Please add the `-DUSE_FREEIMAGE_SYSTEM_LIBS=ON` flag to use PNG and JPEG libraries from the system if project gets unbuildable.

- **Run the build itself:**
```bash
# Run regular GNU Make build with 4 parallel tasks (suggested on 4-core CPU, if you have more cores, use a different number than 4)
make -j 4
```
```bash
# Or run a Ninja build
ninja
```


## Running and debugging a build
The built game will not work until you will prepare the game root. Please prepare the game root until you will be able to run a game. The game root by default is located at your home directory and you can have multiple builds with different configurations and modes, all will use the same game root directory at your home directory.

- Make a folder in your home directory:
```bash
mkdir -p ~/.PGE_Project/thextech/
```

- Download one of two archives with compatible assets:
  * [SMBX 1.3 assets](https://wohlsoft.ru/TheXTech/_downloads/thextech-smbx13-assets-full.7z)
  * [Adventures of Demo assets](https://wohlsoft.ru/TheXTech/_downloads/thextech-adventure-of-demo-assets-full.7z)
- Unpack content of archive into your `~/.PGE_Project/thextech/` directory
- Make in the `~/.PGE_Project/thextech/` directory the "worlds" folder and put any compatible episodes you have (all episodes made for an original SMBX 1.3 and earlier will work here). Optionally you can make the "battle" folder and put a bunch of level fils which will be used for battle arena purposes.
- Once your game root directory is ready, feel free to run the `output/bin/thextech` binary to start a game.